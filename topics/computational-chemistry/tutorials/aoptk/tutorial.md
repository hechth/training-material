---
layout: tutorial_hands_on

title: AI-assisted toxicological literature analysis with the AOP-Toolkit
level: Intermediate

zenodo_link: ''

questions:
  - How can I search literature databases and download publication text in Galaxy?
  - How can a large language model (LLM) extract chemical names and chemical-effect relationships from publications?
  - How do I handle PDFs that are not available as parsed full text?
  - How do I turn per-publication screening results into a traceable study-level result table?

objectives:
  - Retrieve a defined set of publication IDs from PubMed Central / Europe PMC / PubMed with an explicit preprint, licence and full-text policy
  - Obtain publication text as abstracts, parsed full text, or parsed PDFs, and batch large ID lists with dataset collections
  - Run LLM-based chemical identification and chemical-effect relationship screening on a manageable batch
  - Normalise extracted chemical names with PubChem *after* relationship screening, and consolidate per-paper tables into a study-level summary with publication-level evidence

time_estimation: 2H

key_points:
  - "Search for publication IDs first: ID lists can be combined, compared, split and reused for abstract-first or full-text-first strategies"
  - The LLM screening steps are text-in/text-out extraction, not chemical verification - treat outputs as candidate mentions
  - Keep the authors' original chemical wording during relationship screening and normalise names afterwards
  - Collapse, Unique and AOPTK summarisation are different operations - only summarisation keeps publication-level evidence and counts
  - Large LLM batches can hit shared API rate limits - start with a small pilot batch and scale cautiously

tags:
  - literature-mining
  - toxicology
  - llm

contributions:
  authorship:
    - hechth
    # TODO(author): add co-author GTN usernames once they are registered in CONTRIBUTORS.yaml
---

<!-- AUTHOR NOTE: This skeleton was assembled mechanically by the galaxy-training skill
     on 2026-11-27 from (a) AOPTK_Training_Structured_Summary.md, (b) the bundled Galaxy
     workflow, and (c) the Bioinformatics preprint. Every sentence must be reviewed,
     reworded in your own voice, and pilot-run before PR - see AI-policy.md.
     Search for "TODO(author)" markers below. -->

The Adverse Outcome Pathway Toolkit (AOPTK) is a modular pipeline for AI-assisted analysis of toxicological and biomedical literature {% cite Durnik2026aoptk %}.
Starting from a query term, AOPTK retrieves publication identifiers from literature databases, downloads abstracts, parsed full text or PDFs, extracts chemicals and chemical-effect relationships with large language models (LLMs), normalises chemical names, and consolidates the per-publication results into a study-level summary.

The basic sequence is: search literature → obtain publication IDs → download abstracts, parsed
full text, or PDFs → parse PDFs when required → identify chemicals and/or relationships →
normalise chemical identifiers → consolidate and summarise results.
Each stage produces a dataset that can be inspected, reused, combined with other searches, or
processed by a later tool - AOPTK in Galaxy is a modular workflow, not a black box.

Throughout this training, you will learn how to use the AOPTK for your literature search.
If you're running this training on usegalaxy.eu or usegalaxy.cz, you can use the built-in LLMs available.
In case you're running this elsewhere, you might need your own LLM.
AOPTK supports the OpenAI API specification - so if you have a URL for an endpoint and an API key, you're good to go.
Be aware that any costs or rate limits that apply through your LLM provider also apply for using it on Galaxy.
So make sure you know your cost model, since running extensive text analysis might become very expensive on a pay-per-token basis.

Using shared infrastructure means there are restrictions. Some of the built in LLM providers are limited to a fixed number of sessions in parallel.
This is particularly relevant for the chemical-relationship analysis.
So be mindful with the resources - sometimes limiting parallel execution to lower numbers will yield better results. 

> <comment-title>Platforms, versions and reproducibility</comment-title>
>
> - The AOPTK Python repository is the development source of truth; the Galaxy tools are
>   stable packaged snapshots and may lag behind the current Python repository.
> - Always record/check the tool release used for a run. Galaxy stores the tool version,
>   parameters, and execution date in the history, which supports reproducibility.
> - Log in to your Galaxy instance so that histories and results stay associated with your
>   account; important histories should be exported for longer-term archiving.
{: .comment}

> <agenda-title></agenda-title>
>
> In this tutorial, we will cover:
>
> 1. TOC
> {:toc}
>
{: .agenda}

# Search publications

The aoptk query literature tool sends a search term to the selected literature database
through its API and returns publication identifiers - it deliberately does not download
full papers in the same step. Working with IDs makes it easier to combine results from
multiple queries, remove or compare records, and reuse the same search set for abstracts
first and full text later.

Use the same kind of query syntax you would use in the database's web interface, including
Boolean operators, brackets, phrase searching and date limits where supported.
PMC, Europe PMC and PubMed can all be used, but their identifiers and content availability
are not perfectly interchangeable.

> <hands-on-title>Query a literature database</hands-on-title>
>
> 1. Create a new history.
>
>    {% snippet faqs/galaxy/histories_create_new.md %}
>
> 2. Go to **{% icon tool %} [aoptk query literature](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_query_literature/aoptk_query_literature/0.5.0+galaxy7)**
>    - *"Search term"*: `gap junction intercellular communication` <!-- TODO(author): final toy query for the tutorial run -->
>    - *"Literature database"*: `PubMed Central (PMC)`
>    - *"Include preprints"*: `Exclude preprints` <!-- TODO(author): verify exact option labels -->
>    - *"Licence"*: `Only open-access` <!-- TODO(author): verify exact option labels -->
>    - *"Only include publications with full text"*: `Yes`
> 3. Rename the ID list output to `publication_ids` so its size (number of records) is easy to read.
>
>    {% snippet faqs/galaxy/datasets_rename.md name="publication_ids" %}
>
{: .hands_on}

> <tip-title>Check the query in the database's own portal first</tip-title>
>
> Search syntax can differ in practice between databases; quotation marks and other syntax
> may change the retrieved count. Verify the intended record count in the database's web
> interface before running the query in Galaxy.
{: .tip}

> <question-title>Why are the numbers of IDs returned different?</question-title>
>
> 1. The number of IDs returned by the tool differs from the count shown by the database's
>    web portal for the same query. What could explain this?
>
> > <solution-title></solution-title>
> >
> > 1. Query syntax can behave differently between databases and interfaces, and the tool
> >    applies explicit filters (preprints, licence, full-text availability) that the web
> >    portal session may not have applied. Check database-specific results rather than
> >    assuming the same query returns the same records.
> >    Also, some of the publications might have moved or are no longer available, which
> >    is not displayed properly in the website.
> {: .solution}
{: .question}

# Get the publication text

{% include _includes/cyoa-choices.html option1="Download-from-databases" option2="Bring-your-own-PDFs" default="Download-from-databases" text="Do you want to retrieve text from open-access databases, or analyse PDFs from your own collection (e.g. closed-access papers)?" %}

<div class="Download-from-databases" markdown="1">

The download tool accepts a TXT file of publication IDs and retrieves one file per
publication into a Galaxy collection.

| Download option | Use it when… | Important limitation |
| --- | --- | --- |
| Abstracts (TXT) | you want an initial, lighter-weight screen or a quick literature overview | results are abstracts only; they may not contain enough evidence for detailed relationship screening |
| Parsed full text (TXT) | the source provides already extracted full-text text and you want to skip PDF parsing | the plain-text version does not include figures or supplementary material |
| PDFs | you need the full document, including figures and tables | PDF parsing is required before the LLM tools can use the content |

> <hands-on-title>Download publication text</hands-on-title>
>
> 1. Go to **{% icon tool %} [aoptk download publication data](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_download_publication_data/aoptk_download_publication_data/0.5.0+galaxy7)**
>    - {% icon param-file %} *"Publication IDs"*: the ID list from the previous step
>    - *"Literature database"*: `PubMed Central (PMC)`
>    - *"Download"*: `Parsed full text publications`
> 2. Inspect the resulting collection: files are named after the publication IDs, and not
>    every ID necessarily yields a downloadable file.
>
{: .hands_on}

> <question-title></question-title>
>
> 1. Your ID list had 100 IDs but the downloaded collection contains fewer files. Why?
>
> > <solution-title></solution-title>
> >
> > 1. Not every ID necessarily yields a downloadable file (e.g. content not available in
> >    the requested form from that database). Inspect the actual collection and record any
> >    retrieval shortfall.
> {: .solution}
{: .question}

In case of downloading PDF documents, we still need to parse these into the txt format in order to feed them into the analysis pipeline.
AOPTK uses `pymupdf` and `docling` to parse PDF files into text.

> <comment-title>Tables in publications</comment-title>
> It should be noted that tables are treated eventually differently across individual publications, depending of how they are embedded.
> Tables that are included as text will be included natively, images will not be parsed by default.
{: .comment}

> <hands-on-title>Parse the downloaded PDFs</hands-on-title>
>
> Only needed if you downloaded PDFs; skip this step if you downloaded parsed full text.
>
> 1. Go to **{% icon tool %} [aoptk parse PDF](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_parse_pdf/aoptk_parse_pdf/0.5.0+galaxy7)**
>    - {% icon param-files %} *"PDF collection to parse"*: the downloaded PDF collection
>    - *"Use an LLM for scanned PDFs"*: `No` - enable only when pages are image scans
>      rather than machine-readable text (it costs time)
>
{: .hands_on}

> <question-title></question-title>
>
> 1. Why does parsing some PDFs require an LLM?
>
> > <solution-title></solution-title>
> >
> > 1. Normal PDFs contain a machine-readable text layer, which the parser extracts
> >    directly. But scans of old books and articles often consist of a single image of
> >    the page per PDF page - there is no text layer to extract. In that case the tool
> >    feeds the page image to a multimodal LLM, which transcribes it into text in the
> >    background, so the downstream text-based screening tools can process it.
> {: .solution}
{: .question}

</div>

<div class="Bring-your-own-PDFs" markdown="1">

For closed-access or locally held PDFs, parsing your own PDFs is a practical route.
The LLM tools operate on extracted text - they do not reason over a raw PDF file.

<!-- TODO(author): put a small set of toy PDFs on Zenodo and reference them via the
     data library / input_histories so learners can follow this branch without their own PDFs. -->

> <hands-on-title>Parse your own PDFs</hands-on-title>
>
> 1. Create a new history, if you didn't look for IDs from publications before and are starting from a clean slate.
>
>    {% snippet faqs/galaxy/histories_create_new.md %}
>
> 2. Upload one or more PDFs.
>
>    {% snippet faqs/galaxy/datasets_upload.md %}
>
> 2. Go to **{% icon tool %} [aoptk parse PDF](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_parse_pdf/aoptk_parse_pdf/0.5.0+galaxy7)**
>    - {% icon param-files %} *"PDF collection to parse"*: your uploaded PDFs (as a list collection)
>    - *"Use an LLM for scanned PDFs"*: `No` - enable only when pages are image scans
>      rather than machine-readable text (it costs time)
>
{: .hands_on}

> <comment-title>Tables in publications</comment-title>
> It should be noted that tables are treated eventually differently across individual publications, depending of how they are embedded.
> Tables that are included as text will be included natively, images will not be parsed by default.
{: .comment}

> <question-title></question-title>
>
> 1. Why does parsing some PDFs require an LLM?
>
> > <solution-title></solution-title>
> >
> > 1. Normal PDFs contain a machine-readable text layer, which the parser extracts
> >    directly. But scans of old books and articles often consist of a single image of
> >    the page per PDF page - there is no text layer to extract. In that case the tool
> >    feeds the page image to a multimodal LLM, which transcribes it into text in the
> >    background, so the downstream text-based screening tools can process it.
> {: .solution}
{: .question}

</div>

## Batching large collections

Running a tool on a collection can create one job per item, which is convenient for independent work but can overload shared LLM API limits.
Use Galaxy's Split file to dataset collection tool to create manageable sub-collections; the training demonstration uses roughly 50-70 IDs per chunk.

> <warning-title>More parallel jobs is not always faster</warning-title>
>
> Shared API keys, model rate limits and other applications using the same key can cause
> failed requests. Start with a small pilot batch, then scale cautiously. The AOPTK analysis
> retries a failed item up to five times, but retrying against a rate limit might make things worse.
{: .warning}

> <hands-on-title>Split a large ID list into chunks</hands-on-title>
>
> 1. Go to **{% icon tool %} [Split file to dataset collection](toolshed.g2.bx.psu.edu/repos/bgruening/split_file_to_collection/split_file_to_collection/0.5.2)**
>    - {% icon param-file %} *"Input File"*: your publication ID list
>    - *"Mode"*: `Lines` <!-- TODO(author): verify exact option labels -->
>    - *"Number of lines per file / chunk size"*: `50`
> 2. Download the collection before the screening steps and re-run the small pilot first:
>    confirm the search returns the intended records, the download yields the expected file
>    type, and the output table has the expected columns before processing the full study.
>
{: .hands_on}

After either downloading the literature from a database (and eventual PDF parsing) or downloading and parsing the PDF documents, we can start with the analysis.
AOPTK was developed to screen large amounts of scientific documents for mentionings of chemicals and to study the relationship of these chemicals to specific biological effects (e.g., key events, adverse outcomes).
The software offers various options - screen only for chemicals, provide your own list of chemicals and look for relationships to health effects or let the LLM detect the chemicals and described links to health effects directly from the text.
All modes support bringing your own LLM or using the built-in ones.

> <details-title>What is the OpenAI API specification?</details-title>
> The openai-openapi repository publishes a formal, machine-readable description of OpenAI's API — every endpoint with the exact structure of requests and responses, and no commentary.
> It defines precisely how your own tools are connected to a model: how a tool is described, how the model signals that it wants to use one, and how the result is returned so the conversation continues; its Python counterpart, the openai package installed with pip install openai, lets you use those same conventions in just a few lines of code.
> See [the OpenAI API specification](github.com/openai/openai-openapi) and [python API](github.com/openai/openai-python) for more details.
{: .details}

# Screen chemicals and relationships

Internally, the screening tool applies a prompt *template* to each text file and requests a strict machine-readable response.
The prompt can be further customized using the free text field to further specify the analysis.
Note that that part is appended *in verbatim* to the prompt - whatever is specified there could also be detrimental to the analysis, or provide exactly the detail that is needed for this specific use-case.
Decide the analysis mode first:

| Research situation | Approach |
| --- | --- |
| Discover chemicals mentioned in the papers and test their relationships | combined chemicals-and-relationships mode - avoids unnecessary separate passes |
| Test a predefined/custom chemical list | relationships-only mode with a supplied chemical list |
| Both an untargeted and a predefined-list screen | after literature retrieval, split into two parallel analysis tracks, then integrate the results |
| Preserve the wording used by authors | run relationship screening before normalising chemical names |

{% include _includes/cyoa-choices.html option1="Chemicals-and-relationships" option2="Relationships-with-list" option3="Chemicals-only" default="Chemicals-and-relationships" text="Which screening do you need: untargeted discovery of chemicals together with relationships (the workflow default), a relationship screen against a predefined chemical list, or chemical identification only?" %}

<div class="Chemicals-and-relationships" markdown="1">

> <hands-on-title>Identify chemicals and relationships</hands-on-title>
>
> 1. Go to **{% icon tool %} [aoptk find relationships chemicals](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_find_relationships_chemicals/aoptk_find_relationships_chemicals/0.5.0+galaxy7)**
>    - *"Input type"*: `Collection` to spin up one job per batch - means we pass a collection of collections here; use `Single` if you want to run the analysis for every individual publication
>    - {% icon param-collection %} *"Texts to analyze"*: the downloaded/parsed texts
>    - *"Model source"*: `Models provided through Galaxy` - to use the built in models
>    - *"Model"*: keep the built-in default (`gpt-oss-120b`) - note that this is subject to change and might be a different model by the time you're absolving this tutorial <!-- TODO(author): verify which models are available on your target instance -->
>    - *"Analysis goal"*: `Identify chemicals and relationships` <!-- TODO(author): verify option label -->
>    - *"Biological effect(s)"*: `inhibition of gap junction intercellular communication (GJIC)` <!-- TODO(author): verify param label of the effects repeat -->
>    - *"Relationship types"*: `causative` (multiple can be selected) <!-- TODO(author): verify param label -->
>    - *"Additional instructions"*: `WB-F344 rat liver epithelial cells; scrape-loading dye transfer technique` <!-- TODO(author): verify param label -->
>
{: .hands_on}

</div>

<div class="Relationships-with-list" markdown="1">

> <hands-on-title>Screen a predefined chemical list</hands-on-title>
>
> 1. Prepare a TSV with one column of chemical names. <!-- TODO(author): add the curated list to Zenodo/data library -->
> 2. Go to **{% icon tool %} [aoptk find relationships chemicals](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_find_relationships_chemicals/aoptk_find_relationships_chemicals/0.5.0+galaxy7)**
>    - *"Input type"*: `Every text file in a collection`
>    - {% icon param-collection %} *"Texts to analyze"*: your texts
>    - *"Analysis goal"*: `Identify relationships` <!-- TODO(author): verify option label -->
>    - {% icon param-file %} *"Chemical lists"*: your TSV (or collection of TSVs)
>    - *"Reference chemical column"*: the name of the name column
>    - effects/relationships/additional instructions as in the combined mode
>
{: .hands_on}

</div>

<div class="Chemicals-only" markdown="1">

> <hands-on-title>Identify chemicals only</hands-on-title>
>
> 1. Go to **{% icon tool %} [aoptk find relationships chemicals](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_find_relationships_chemicals/aoptk_find_relationships_chemicals/0.5.0+galaxy7)**
>    - *"Input type"*: `Every text file in a collection`
>    - {% icon param-collection %} *"Texts to analyze"*: your texts
>    - *"Analysis goal"*: `Identify chemicals` <!-- TODO(author): verify option label -->
>
{: .hands_on}

Chemical identification asks the LLM to extract anything it recognises as a chemical name.
This stage is extraction, not chemical verification or database matching - it can return
abbreviations, assay names or ambiguous strings that need domain review.

</div>

> <warning-title>The number of prompts can grow quickly</warning-title>
>
> The prompt is assembled per chemical × relationship × effect × publication combination:
> 100 chemicals × 2 relationship types × 3 effects × 500 papers would require about
> 300,000 LLM prompts. Keep the chemical list, effects and relationship types focused.
{: .warning}

> <question-title></question-title>
>
> 1. The screening output contains an assay name and an abbreviation that are not actual
>    chemicals. Is the tool broken?
>
> > <solution-title></solution-title>
> >
> > 1. No - this stage is extraction, not chemical verification. The model returns candidate
> >    mentions; its reasoning is not transparent, so ambiguous abbreviations, assay names
> >    and synonyms must be reviewed manually (or filtered by normalisation).
> {: .solution}
{: .question}

# Consolidate the per-paper tables

Per-paper outputs must be combined into one table before normalisation and study-level
summarisation. Do not confuse the table operations:

| Operation | What it does | What it does not do |
| --- | --- | --- |
| Collapse collection | concatenates per-paper result tables into one longer table; publication IDs remain in rows if present | harmonise names, deduplicate rows, combine related substances |
| Unique | keeps one occurrence per selected column(s); useful for exact identifiers such as InChIKey | compare meanings - applied to names it treats synonyms as different and discards other publication rows |
| AOPTK summarise results | groups/pivots the screened results into a study-level view, aligning entities and retaining publication-level evidence/counts | simple concatenation or keep-first-occurrence behaviour |

> <hands-on-title>Collapse per-paper tables into one table</hands-on-title>
>
> 1. Go to **{% icon tool %} [Flatten collection](__FLATTEN__)**
>    - {% icon param-collection %} *"Flatten"*: the nested result collections from the screening step
> 2. Go to **{% icon tool %} [Collapse Collection](toolshed.g2.bx.psu.edu/repos/nml/collapse_collections/collapse_dataset/5.1.0)**
>    - *"Flatten"*: the flattened collection
>    - *"Column separators"*: `Tab`
>    - *"Type"*: `Append` <!-- TODO(author): verify exact collapse option labels -->
>
{: .hands_on}

> <question-title></question-title>
>
> 1. You want to know, for each chemical, in how many publications it appeared - is "Unique"
>    on the chemical column the right operation?
>
> > <solution-title></solution-title>
> >
> > 1. No - a simple "Unique" operation drops the other papers in which a chemical appeared
> >    and only compares strings. Use structure identifiers (e.g. InChIKey) for structure-level
> >    deduplication, and use AOPTK summarisation when publication-level evidence and counts
> >    must be retained.
> {: .solution}
{: .question}

# Normalise chemical names

Normalisation comes **after** relationship screening: otherwise a paper's own wording could
be replaced with a synonym before the model is asked whether the paper describes the
relationship. The normalisation tool uses PubChem synonyms to add a heading field.

> <hands-on-title>Normalise extracted chemical names with PubChem</hands-on-title>
>
> 1. Go to **{% icon tool %} [aoptk normalize chemicals](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_normalize_chemicals/aoptk_normalize_chemicals/0.5.0+galaxy7)**
>    - *"Normalization method"*: `PubChem`
>    - {% icon param-file %} *"Input TSV"*: the collapsed table from the previous step
>    - *"Chemical column"*: the column with the extracted chemical names
>
{: .hands_on}

> <question-title></question-title>
>
> 1. Some rows have a heading identical to the original name. Does that prove the name was
>    identified?
>
> > <solution-title></solution-title>
> >
> > 1. No - if PubChem does not resolve a name, the original text may simply be carried
> >    forward, so an unchanged heading does not prove successful identification. PubChem
> >    naming is also not perfectly consistent (a heading can be a common or an IUPAC name),
> >    so review important matches manually.
> {: .solution}
{: .question}

> <details-title>Broader identifier mapping</details-title>
>
> For structure-level identifiers (InChI/InChIKey, formula, KEGG, HMDB, CAS, …) the training
> demonstrated MS Meta Enhancer, a separate Galaxy tool. It expects specific input column
> names (e.g. "compound name") and leaves output fields blank when it cannot resolve an
> entry - use those blanks to filter unresolved candidates. In the demonstrated case study,
> 19,864 extracted entries from 1,000 papers reached about 76% IUPAC-name coverage, and
> reducing to unique InChIKeys left 3,335 structures. These figures illustrate that example,
> not a performance guarantee.
> <!-- TODO(author): link the MS Meta Enhancer tool once its ToolShed URL/version is fixed -->
{: .details}

# Summarise at study level

> <hands-on-title>Summarise at study level</hands-on-title>
>
> 1. Go to **{% icon tool %} [aoptk summarize results](toolshed.g2.bx.psu.edu/repos/recetox/aoptk_final_modification/aoptk_final_modification/0.5.0+galaxy7)**
>    - {% icon param-file %} *"Input"*: the collapsed (and normalised) table
>    - *"Chemical column"*: the chemical column of your table <!-- TODO(author): final column index used in the demo was 5 -->
> 2. The summary groups aligned chemical/effect/relationship records and shows the number of
>    hits and the publications in which they were found.
>
{: .hands_on}

# Review, troubleshoot and archive

External literature databases, network transfer and LLM services make the workflow somewhat
fragile. Jobs can be slow, fail due to rate limits, or fail because some source records are
unavailable.

> <comment-title>Troubleshooting rules</comment-title>
>
> - For failed jobs, inspect the red dataset's error details, including the error message
>   and command line; Galaxy's help control can route an error report to the Galaxy Help forum.
> - Use small test runs first; confirm expected record counts, file types and table columns
>   before processing the full study.
> - Keep a record of tool versions and parameters in the Galaxy history, and export important
>   histories and results (e.g. to Zenodo) rather than relying only on an online workspace.
> - Treat chemical extraction, PubChem mapping and any LLM-assisted name alignment as
>   separate layers with different confidence levels; review ambiguous records manually.
{: .comment}

> <details-title>Suggested first run: a low-risk checklist</details-title>
>
> 1. Log in to Galaxy and create a new history for the project.
> 2. Draft the search in the target database's web interface; verify syntax, filters and expected result count.
> 3. Run the AOPTK literature query and save the ID list with a meaningful dataset name.
> 4. Download a small subset of abstracts or parsed full text first; check that the expected files arrive.
> 5. Choose a manageable collection/batch size and confirm which LLM model/API is available and what rate limit applies.
> 6. Run chemical identification or a combined screen on the pilot subset.
> 7. Inspect the per-paper outputs, then collapse them only when a single long table is useful.
> 8. Normalise names after relationship screening; prefer structure identifiers such as InChIKey for structure-based deduplication.
> 9. Use AOPTK summarisation when publication-level evidence and counts must be retained.
> 10. Review uncertain matches and failed records, then export the relevant history and result files.
{: .details}

# Conclusion

In this tutorial, we retrieved a defined set of publications, screened them with an LLM for
chemicals and chemical-effect relationships, normalised chemical names, and consolidated the
results into a traceable study-level summary. <!-- TODO(author): 2-3 sentences of your own:
  what to explore next (chemical toolbox: descriptors, format conversion, SMARTS filtering -
  mentioned in the training as adjacent Galaxy capabilities), and where AOPTK is heading
  (progress logging, more relationship concepts, figure extraction). -->

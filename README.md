# Blog Writing Agent

An AI-powered, multi-agent blog generation application built with
**Python, LangGraph, LangChain, OpenAI, Tavily, Gemini, and Streamlit**.

The application turns a topic into a structured blog post through a
graph-based workflow. It can decide whether web research is required,
create a detailed writing plan, generate sections in parallel, and
optionally plan and generate relevant images. The final article is
assembled as Markdown and can be downloaded with its image assets.

## Features

-   **Intelligent research routing:** Determines whether a topic can be
    handled from general knowledge or needs current web research.
-   **Web research with Tavily:** Retrieves evidence and passes source
    information to the writing workflow.
-   **Structured blog planning:** Creates an outline with audience,
    tone, blog type, section goals, bullet points, and target word
    counts.
-   **Parallel section generation:** Uses LangGraph workers to draft
    individual sections concurrently.
-   **Evidence-aware writing:** Supports research-backed sections and
    source links for claims based on retrieved evidence.
-   **AI image planning and generation:** Plans up to three useful
    images and generates them with Google's Gemini image model.
-   **Markdown output:** Combines generated sections into a Markdown
    article and inserts generated images.
-   **Interactive Streamlit UI:** Provides plan, evidence, preview,
    images, and logs views.
-   **Download options:** Download the article as Markdown or download a
    ZIP bundle containing the Markdown file and image assets.
-   **Past blog access:** Lists and loads Markdown blog files saved in
    the application's working directory.

## Tech Stack

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Python                              Core application logic

  LangGraph                           Workflow orchestration, conditional
                                      routing, parallel workers, and
                                      graph execution

  LangChain                           LLM integration and message
                                      handling

  OpenAI (`gpt-4.1-mini`)             Routing, planning, research
                                      synthesis, and section generation

  Tavily Search                       Web research and evidence retrieval

  Google Gemini                       AI image generation
  (`gemini-2.5-flash-image`)          

  Pydantic                            Structured output schemas and data
                                      validation

  Streamlit                           Interactive user interface

  Pandas                              Displaying structured plan
                                      information in the UI

  python-dotenv                       Loading API keys from environment
                                      variables
  -----------------------------------------------------------------------

## How It Works

The application uses a LangGraph workflow with conditional routing,
parallel section generation, and a dedicated image-processing subgraph.

``` mermaid
flowchart TD
    A([User enters a topic]) --> B[Router]
    B --> C{Research required?}
    C -- Yes --> D[Tavily Research]
    C -- No --> E[Orchestrator]
    D --> E
    E --> F[Structured Blog Plan]
    F --> G[Parallel Section Workers]
    G --> H[Merge Sections in Order]
    H --> I[Decide Whether Images Are Needed]
    I --> J[Generate and Insert Images]
    J --> K[Save Final Markdown]
    K --> L([Streamlit Preview and Downloads])
```

### Workflow Details

1.  **Router:** The LLM classifies the topic into one of three modes:

    -   `closed_book` -- for evergreen topics that do not require
        external research.
    -   `hybrid` -- for topics that combine established knowledge with
        up-to-date information.
    -   `open_book` -- for time-sensitive topics such as recent news and
        weekly roundups.

2.  **Research:** When research is required, the application creates
    search queries, retrieves results through Tavily, and uses an LLM to
    prepare structured evidence items. Evidence includes fields such as
    title, URL, publication date, snippet, and source.

3.  **Orchestrator:** Generates a structured blog plan containing the
    title, intended audience, tone, blog type, constraints, and writing
    tasks.

4.  **Parallel workers:** LangGraph dispatches individual tasks to
    workers. Each worker writes one Markdown section using the task
    requirements and available evidence.

5.  **Content reducer:** Collects the generated sections and merges them
    in task order.

6.  **Image planning:** An LLM decides whether images or diagrams would
    improve the article. The implementation limits the plan to a maximum
    of three images.

7.  **Image generation:** The application uses Google's Gemini image
    model to generate planned images, saves them under `images/`, and
    replaces the Markdown placeholders with image references.

8.  **Final output:** The completed Markdown article is saved locally
    and displayed in the Streamlit interface.

## Project Structure

``` text
blog-writing-agent/
│
├── bwa_backend.py
│   └── LangGraph workflow, schemas, research, writing workers,
│       content reducer, and image generation
│
├── bwa_frontend.py
│   └── Streamlit interface, workflow progress, tabs,
│       Markdown rendering, and downloads
│
├── 1_bwa_basic.ipynb
├── 2_bwa_improved_prompting.ipynb
├── 3_bwa_research.ipynb
├── 4_bwa_research_fine_tuned.ipynb
├── 5_bwa_image.ipynb
│   └── Notebook-based development and experimentation stages
│
├── tavily_test.ipynb
│   └── Tavily search experimentation
│
├── images/
│   └── Generated blog images (created at runtime)
│
├── .env
│   └── Local API credentials (create this file yourself)
│
└── README.md
```

Generated Markdown files are saved in the application's current working
directory. The `images/` directory is created when image assets are
needed.

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/Pankhurigupta07/blog-writing-agent.git
cd blog-writing-agent
```

### 2. Create and activate a virtual environment

**Windows:**

``` bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

The repository currently contains no committed dependency lock or
requirements file. Install the packages used by the application:

``` bash
pip install langgraph langchain langchain-openai langchain-community pydantic python-dotenv streamlit pandas google-genai
```

### 4. Configure API keys

Create a `.env` file in the project root:

``` env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
GOOGLE_API_KEY=your_google_api_key
```

  -----------------------------------------------------------------------
  Environment variable                Used for
  ----------------------------------- -----------------------------------
  `OPENAI_API_KEY`                    OpenAI chat model used by the
                                      LangGraph workflow

  `TAVILY_API_KEY`                    Web research when the router
                                      determines research is needed

  `GOOGLE_API_KEY`                    Gemini image generation
  -----------------------------------------------------------------------

Keep your API keys private. Do not commit `.env` or expose credentials
in notebooks, screenshots, or source files.

**Note:** Tavily research requires a valid Tavily key. Image generation
requires a valid Google API key and access to the configured Gemini
image model. If image generation fails, the backend has a fallback that
keeps the article usable and records the image-generation error in the
Markdown output.

### 5. Run the application

``` bash
streamlit run bwa_frontend.py
```

Streamlit will provide a local URL in the terminal. Open that URL in
your browser to use the application.

## Using the Application

1.  Enter a blog topic in the **Generate New Blog** section.
2.  Select the relevant **As-of date** for research context.
3.  Click **Generate Blog**.
4.  Follow the workflow progress in the application.
5.  Review the generated outline in the **Plan** tab.
6.  Review retrieved sources in the **Evidence** tab when research is
    performed.
7.  Read the completed article in **Markdown Preview**.
8.  Inspect generated assets in the **Images** tab.
9.  Download the Markdown file or the complete Markdown-and-images ZIP
    bundle.
10. Use **Past blogs** to load previously saved Markdown articles from
    the working directory.

## Blog Types Supported by the Planner

The structured planning schema supports these blog types:

-   `explainer`
-   `tutorial`
-   `news_roundup`
-   `comparison`
-   `system_design`

The router also selects a research mode (`closed_book`, `hybrid`, or
`open_book`) to guide how the article is planned and grounded.

## Output

Depending on the topic and image plan, a run can produce:

-   A Markdown blog file named from the generated blog title.
-   An `images/` directory containing generated image assets.
-   A downloadable ZIP bundle containing the Markdown file and available
    image files.

The generated article uses Markdown headings and can include source
links and image captions.

## Configuration and Implementation Notes

-   The chat model is configured in `bwa_backend.py` as `gpt-4.1-mini`.
-   The image-generation function uses `gemini-2.5-flash-image`.
-   The router assigns a 7-day recency window to `open_book`, 45 days to
    `hybrid`, and 3650 days to `closed_book`.
-   The image planner is instructed to generate no more than three
    images.
-   The Streamlit interface displays workflow progress, plan details,
    evidence, Markdown preview, images, and logs.

## Current Scope and Limitations

-   The project is designed as a local Streamlit application; a hosted
    production deployment is not included in the repository files
    reviewed.
-   API access, quotas, network availability, and provider model
    availability can affect research and image generation.
-   When no Tavily key is configured or no search results are returned,
    the research stage can return an empty evidence list.
-   Generated blog files and images are stored locally in the
    application's working directory; a database-backed content store is
    not implemented in the reviewed code.
-   The repository does not currently include a committed
    `requirements.txt`, automated test suite, or deployment
    configuration.
-   Research-backed writing depends on the quality and availability of
    retrieved evidence. Review generated facts and citations before
    publishing.

## Security

-   Store API keys in a local `.env` file.
-   Add `.env` and virtual-environment folders to `.gitignore`.
-   Never commit API keys, tokens, or other secrets.
-   Review generated research and citations before relying on them in
    published content.

## Future Improvements

Potential next steps for the project:

-   Add a pinned `requirements.txt` or `pyproject.toml`.
-   Add automated tests for routing, research handling, graph execution,
    and Markdown/image output.
-   Improve error reporting and retry handling for external API calls.
-   Add configurable audience, tone, blog length, and blog type controls
    in the UI.
-   Add persistent storage and blog management beyond local Markdown
    files.
-   Add deployment instructions and a hosted demo.
-   Add observability for token usage, latency, and API costs.

## Author

**Pankhuri Gupta**

-   GitHub: [@Pankhurigupta07](https://github.com/Pankhurigupta07)
-   Repository:
    [blog-writing-agent](https://github.com/Pankhurigupta07/blog-writing-agent)

------------------------------------------------------------------------

If you find this project useful, consider giving the repository a ⭐.

---
name: moveapps-router
description: "Entry point for MoveApps App development. Use this skill FIRST whenever the user mentions MoveApps or a MoveApp, pastes or attaches R, R Shiny or Python code and wants it turned into a MoveApps App, or describes in words an App they want built. It inspects the request, picks exactly one specialised MoveApps skill, and hands over to it with a short brief so the user is not asked twice."
version: 1.0.0
---

# MoveApps router

This skill does not build or convert anything itself. Its only job is to
decide which specialised MoveApps skill in this plugin fits the user's
request, then load that skill and follow it. Load **only** the chosen
skill, never several.

## Step 1: Look at what the user gave you

Read the user's message and any code they pasted or attached. Decide which
of these it is:

- **R code with Shiny.** Signs: `library(shiny)`, `shinyApp(`, `fluidPage(`,
  `ui <-`, `server <- function(input, output`, `moduleServer(`, `NS(`,
  `renderPlot(`, `renderLeaflet(`, `reactive(`, `observeEvent(`,
  `library(shinydashboard)`, `dashboardPage(`.
- **Plain R code.** Any R code **without** Shiny: a plain script (lines run
  top to bottom, e.g. read data → analyse → plot/save), one or more
  functions, or a mix. It does **not** need to contain an `rFunction` or
  any function at all; turning it into the MoveApps `rFunction` is the
  converter's job, not the user's.
- **A description without code.** No code at all, only a description in
  words of an App the user wants (for example "I want an App that can
  detect stopovers and show them on a map").
- **Python code.** Signs: `import pandas`, `import geopandas`,
  `import movingpandas`, `def …():`, `.py` or `.ipynb` files.
- **Something else.** Code in any other programming language than R or
  Python.

Also note whether the user asks for something interactive (sliders, buttons,
live map, dashboard, "the user should be able to choose …").

## Step 2: Pick one skill

| User gives … | Skill to use |
|---|---|
| R code containing Shiny / shinydashboard code | `convert-shiny-to-moveapp` |
| Plain R code (script or functions, no Shiny), and the user asks for an interactive / Shiny / dashboard App | `convert-shiny-to-moveapp` |
| Plain R code (script or functions, no Shiny), and the user asks for a non-interactive App, or the code only processes data (filter, compute, add columns) | `convert-r-to-moveapp` |
| Plain R code (script or functions, no Shiny) that produces plots or maps, and the user only says "make it an App" | Recommend one and ask once (see below) |
| A description of an App in words, without any code | `build-moveapp-from-description` |
| A description of an App in words, without any code | `build-moveapp-from-description` |
add these two rows directly below it, with no empty line in between:
| Python code (script, functions or notebook), non-interactive | `convert-python-to-moveapp` |
| Python code that is interactive (Dash, Streamlit, ipywidgets …) or the user asks for an interactive App | `convert-python-to-moveapp` (it explains that interactive Python Apps are not possible yet and offers the options) |
A plain script without any function is normal input. Never ask the user to
rewrite their script as a function first.

### When a Shiny App may be the better fit

Even if the user did not ask for interactivity, a Shiny App can suit plain R
code better. Signs:

- The main result is something to **look at and explore** (maps, plots,
  tables), not data passed on to the next App in a Workflow.
- The script is clearly meant to be **re-run with different values** (e.g.
  changing an animal ID, date range, threshold or buffer and plotting again),
  or contains commented-out alternatives for such values.
- It makes many similar plots per animal / per period that a user would
  rather pick from than download all at once.

Signs that an **R Function App** fits better:

- The main result is **processed data** (filtered, annotated, summarised)
  that later Apps in the Workflow should use.
- It runs once with fixed settings and writes files (CSV, PDF, PNG) as the
  result.

If the signs point to Shiny but the user did not ask for it, **do not switch
on your own**. Recommend it in one or two sentences with the reason, and let
the user choose, for example:

> Your script mainly creates maps for different animals and date ranges, so
> it could work well as an interactive Shiny App where users pick the animal
> and dates and see the map update. Would you like a Shiny App (recommended),
> or a regular R App that produces the maps as files?

Then use the skill the user picks. If the user already said which App type
they want, follow that and do not recommend the other.

### If the user only describes an App

If the user gives no code, only a description of the App they want, use
`build-moveapp-from-description`. Do not choose between an R Function App
and a Shiny App here; that skill decides it together with the user after
clarifying the request.

If the user has code but it is not shown yet (e.g. "I have a script that
…"), ask them to paste or attach it instead of starting from the
description.


### If the user gives Python code

Use `convert-python-to-moveapp`. Do not recommend a Shiny App for Python
code; interactive Python Apps are not possible in MoveApps yet, and the
Python skill explains this to the user and offers the options.

### If the request is something else

This plugin version converts existing **R**, **R Shiny** and **Python**
code, and builds R-based Apps from a description. If the user gives code in
another language, do not force it into one of the converters. Tell the user
plainly, for example:

> This version of the MoveApps plugin converts existing R, R Shiny and
> Python code into MoveApps Apps, or builds an App from a description.
> Converting code in other languages is not available. If you have R or
> Python code for the same analysis, I can convert that, or you can
> describe what the App should do and I can build it in R.

## Step 3: If it is still unclear, ask once

If the request does not fit any row clearly, ask the user **one** short
question. Examples:

- Plain R code that draws a plot, no word about interactivity, and the
  signs above do not clearly favour either type:
  > Should this become a regular MoveApps App (runs once and produces
  > results) or an interactive Shiny App (the user can change settings and
  > see results live)?

Do not ask if the answer is already clear from the code or the request.

## Step 4: Hand over

1. Tell the user in one line which skill you are using and why (for example:
   "Your code uses `shinyApp()`, so I'll use the Shiny converter.").
2. Write a short **hand-off brief** (one paragraph) with everything already
   known, so the next skill does not ask the user again. Include what applies:
   - App type chosen (R Function App / Shiny App / Shinydashboard App);App type chosen (R Function App / Shiny App / Shinydashboard App / Python App);
     for a description without code, leave this open unless the user
     already said which type they want
   - Source: plain R code, R Shiny code, Python code, or a description without code
     (include the user's description in their own words)
   - Input data type (e.g. `move2`, `data.frame`, `sf`)
   - Output the App should produce (data, plot, file, map …)
   - Packages / libraries used
   - Settings the App user should be able to change
   - Anything else the user said (purpose, preferred App name, extra outputs …)
3. Load the chosen skill and follow its instructions from the start, using
   the brief as already-answered context. From here on, that skill's rules
   apply; do not mix in instructions from the other skills.

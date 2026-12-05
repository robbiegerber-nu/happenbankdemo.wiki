# Iteration Log — Landing page

[Home](Home) › 3 — Dashboards › [3b — Iteration Log](3b-Iteration-Log) › **Landing page**

**4 iterations · 8 changes** · [Open it](https://robbiegerber-nu.github.io/happenbankdemo/)

A home page that says what each dashboard is for and what it measures. I decided the setup could be easier to use: the main address opened the Data Quality Dashboard, and the others could only be found through the toolbar menus. I kept the toolbar and introduced this page.

| Version | What prompted it | What I changed | Changes |
|---|---|---|:---:|
| [**Mockup review 1**](#user-content-landing-v1) | Users care most about the content, but the picture came first | Moved the text above the picture | 1 |
| [**Mockup review 2**](#user-content-landing-v1) | One card was laid out differently from the rest, which was confusing | Made the Data Quality card match | 1 |
| [**v2**](#user-content-landing-v2) | A link called "Phone service level" opened the whole dashboard, not just phone service level | Metric names became hover-over explanations | 5 |
| [**v2.1**](#user-content-landing-v2-1) | Pictures still showed the old "better" and "worse" labels | Regenerated the six affected pictures, and made it a rule | 1 |

**The pattern:** two rounds on a mockup before publishing (v1), then two after using the published page.

## Details

<a name="landing-v1"></a>

<details>
<summary><b>v1 &middot; Which dashboard do I need? (first version, after two mockup reviews)</b></summary>

**Goal:** I decided the setup could be easier to use. The main address opened the Data Quality Dashboard, and the only way to find the other dashboards was through the toolbar menus, which give names but not what each one covers. I kept the toolbar and introduced a landing page. I reviewed a working mockup and changed it twice before publishing.

| Change | Why | Type |
|---|---|---|
| **Landing page at the main address**, one card per dashboard, grouped like the toolbar | Users can see everything that's available and choose, instead of opening menus to find out | Usability |
| **Each card has the name, the question it answers, a plain description and its main metrics** | Users can tell which dashboard they need before opening it | Clarity |
| **A picture of each dashboard** | Shows what to expect | Clarity |
| **The whole card opens the dashboard** | A large, easy target | Usability |
| **Mockup review: text moved above the picture** | Users care most about the content, so it comes first | Usability |
| **Mockup review: the Data Quality card made the same as the rest** | It was the only one with the picture beside the text, which was confusing | Clarity |
| **Data Quality moved to its own page**; old links to a run, tab, filter or incident go there automatically | Made room for the landing page without breaking shared links | Usability |

![Landing page v1: metric names as links](images/landing-v1.png)

**Review found**
- The metric names were links, and that was confusing. Someone who clicks a link called "Phone service level" expects to see only phone service level results. Instead, it opened the whole dashboard.

</details>

<a name="landing-v2"></a>

<details>
<summary><b>v2 &middot; Metric names explain, they don't navigate</b> &nbsp;(5 changes)</summary>

**Goal:** make every click do what the user expects. A metric name now tells you what the metric means, and "Open dashboard" takes you there.

| Change | Why | Type |
|---|---|---|
| **Metric names became hover-over explanations** instead of links to the dashboard | A link named after one metric promises only that metric's results, and the dashboard shows much more | Clarity |
| **Each metric explained in plain English** | Users who don't know a term can understand it before opening a dashboard | Clarity |
| **Metric names no longer look like buttons:** soft shading and a dotted underline | They look like something to read about, not somewhere to go | Clarity |
| **Pointing at a metric no longer highlights the card, and the gaps between metrics open nothing** | No accidental trips to a dashboard | Usability |
| **The intro line says how the page works** | Hover or tap for the meaning, then "Open dashboard" for the results | Clarity |

The explanations also work by keyboard and by tap, and Esc closes them. axe-core found no violations on the page, in light and dark mode, at desktop and phone widths. It couldn't judge the icon-only menu and theme buttons.

![Landing page v2: the explanation of phone service level](images/landing-v2.png)

**What I learned building v2**
- **A link's name is a promise.** The links worked, and each one selected the right metric. They were still confusing, because the page they opened showed more than the name said.

</details>

<a name="landing-v2-1"></a>

<details>
<summary><b>v2.1 &middot; Pictures that match the dashboards</b> &nbsp;(1 change)</summary>

**Request:** the pictures still showed the old language after the [change labels](3b-Iteration-Log-Operational-Dashboards#user-content-ops-labels) were updated.

| Change | Why | Type |
|---|---|---|
| **Six pictures regenerated** (Executive Scorecard, Service, Coaching, Drivers, Customer Experience and Launch) | The landing page should show what users will find when they open a dashboard | Fixes & polish |

The other six showed no old labels, so they were left alone.

**What I learned building v2.1**
- **A picture is a copy, and copies go out of date.** A change to a dashboard isn't finished until its picture matches. That is now a [rule](3b-Iteration-Log#user-content-rules), and a script takes the pictures with the same framing.

</details>

---
← [Data Quality Dashboard](3b-Iteration-Log-Data-Quality-Dashboard) · [3b — Iteration Log](3b-Iteration-Log) · **Next:** [Executive Scorecard](3b-Iteration-Log-Executive-Scorecard) →

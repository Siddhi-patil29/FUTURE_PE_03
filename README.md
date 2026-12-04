# SEO ContentCraft AI – Blog & Content Cluster Generator

**Future Interns | Task 03 – AI SEO Blog & Content Cluster Generator**

A reusable prompt-engineering system for planning and creating SEO-focused blog content for a local service business. This project demonstrates how AI tools can support keyword ideation, search-intent mapping, blog generation, content clustering, internal linking and local SEO planning.

**Industry:** HVAC & Air Conditioning Services  
**Concept business:** Nashik ClimateCare  
**Target location:** Nashik, Maharashtra, India  
**Repository:** FUTURE_PE_03

> **Portfolio disclosure:** Nashik ClimateCare is a fictional concept-business identity created for this project. The content is a demonstration pack, not a live business website or verified service offer. Keyword suggestions are qualitative; no live search-volume, keyword-difficulty, ranking, traffic or lead metrics are claimed.

---

## Project overview

The goal was to build a modular and reusable prompt system that can generate helpful, search-intent-aligned content for a service-based business.

The completed sample content pack includes:
- **1 pillar blog** covering the broad HVAC and air-conditioning topic.
- **5 supporting blogs** addressing specific customer questions.
- **Keyword research and search-intent mapping** to organise topic ideas.
- **Content cluster map** connecting the pillar and supporting articles.
- **Internal-linking strategy** with suggested relationships and anchor text.
- **Local SEO strategy** focused on Nashik.
- **Reusable prompt templates** for each stage of the workflow.
- **Workflow documentation** describing tools, prompt methods and human review.

## Business brief

| Field | Project details |
|---|---|
| Business identity | Nashik ClimateCare (fictional concept) |
| Industry | HVAC & Air Conditioning Services |
| Location | Nashik, Maharashtra, India |
| Target audience | Homeowners, office owners, SMEs and commercial property managers |
| Example services | AC installation, AC repair, HVAC maintenance, commercial cooling and energy-efficiency guidance |
| Content objective | Attract relevant local visitors, provide useful information and support service enquiries |
| Brand voice | Professional, informative, trustworthy, simple and customer-focused |

Business claims such as prices, certifications, years of experience, warranties, service guarantees, testimonials and exact service coverage must be verified before use by a real business.

## SEO content pack

### Pillar blog

**Complete Guide to Air Conditioning and HVAC Services for Homes and Businesses in Nashik**

A broad guide introducing HVAC concepts, system options, installation, repair, maintenance, commercial cooling and energy-efficiency considerations.

[Read the pillar blog](outputs/pillar-blog.md)

### Supporting blogs

| No. | Article | Main topic |
|---|---|---|
| 01 | [Common Reasons Your AC Is Not Cooling and What to Do](outputs/supporting-blog-01.md) | Troubleshooting and safe first checks |
| 02 | [AC Maintenance Checklist for Homeowners](outputs/supporting-blog-02.md) | Preventive maintenance |
| 03 | [Split AC vs Window AC: Which Is Suitable for Your Room?](outputs/supporting-blog-03.md) | AC type comparison |
| 04 | [How to Reduce AC Electricity Consumption: Practical Energy-Saving Tips](outputs/supporting-blog-04.md) | Energy-saving habits |
| 05 | [Choosing the Right HVAC System for a Small Office](outputs/supporting-blog-05.md) | Small-office HVAC selection |

## Reusable prompt system

The prompts are modular so the workflow can be adapted to another business by updating its verified business brief.

| Prompt | Purpose |
|---|---|
| [01 – Master SEO Prompt](prompts/01-master-seo-prompt.md) | Defines role, business context, goals and content standards |
| [02 – Keyword Research Prompt](prompts/02-keyword-research-prompt.md) | Generates keyword themes and intent mapping |
| [03 – Blog Outline Prompt](prompts/03-blog-outline-prompt.md) | Creates structured H1–H3 blog outlines |
| [04 – Pillar Blog Prompt](prompts/04-pillar-blog-prompt.md) | Generates a comprehensive pillar article |
| [05 – Supporting Blog Prompt](prompts/05-supporting-blog-prompt.md) | Generates focused supporting articles |
| [06 – Content Cluster Prompt](prompts/06-content-cluster-prompt.md) | Plans pillar topics, supporting topics and relationships |
| [07 – Local SEO Prompt](prompts/07-local-seo-prompt.md) | Plans location-aware content and local SEO actions |

## Research and strategy

- [Keyword Research](research/keyword-research.md) – qualitative keyword themes and topic opportunities.
- [Search Intent Mapping](research/search-intent-mapping.md) – informational, commercial, transactional and navigational intent.
- [Content Cluster Map](strategy/content-cluster-map.md) – pillar and supporting article architecture.
- [Internal Linking Strategy](strategy/internal-linking-strategy.md) – contextual link relationships and suggested anchor text.
- [Local SEO Strategy](strategy/local-seo-strategy.md) – Nashik-focused local SEO planning and validation.

## Workflow and tools

The workflow follows a sequence of research, planning, drafting and review:

1. Define the business profile, audience, location and content goals.
2. Generate keyword ideas and classify likely search intent.
3. Create blog outlines with headings, FAQs and metadata.
4. Generate the pillar blog.
5. Generate five supporting blogs.
6. Map the content cluster and keyword ownership.
7. Plan contextual internal links.
8. Develop the local SEO strategy.
9. Review technical accuracy, factual claims, readability and links.
10. Organise the deliverables in GitHub.

**Tools used / documented**
- **ChatGPT:** Prompt development, content planning, drafting and refinement.
- **GitHub:** Version-controlled storage and project organisation.
- **Markdown:** Reusable prompt templates, research, articles and documentation.
- **Google Search, autocomplete, People Also Ask and Google Trends:** Suggested methods for validating keyword ideas before a real campaign.
- **Google Search Console:** Suggested for monitoring a real published website.

Optional research and analytics tools are documented as future validation methods, not as proof that live metrics were collected.

[Read the full workflow and tools documentation](documentation/workflow-and-tools.md)

## Repository structure

```text
FUTURE_PE_03/
├── README.md
├── prompts/
│   ├── 01-master-seo-prompt.md
│   ├── 02-keyword-research-prompt.md
│   ├── 03-blog-outline-prompt.md
│   ├── 04-pillar-blog-prompt.md
│   ├── 05-supporting-blog-prompt.md
│   ├── 06-content-cluster-prompt.md
│   └── 07-local-seo-prompt.md
├── research/
│   ├── keyword-research.md
│   └── search-intent-mapping.md
├── outputs/
│   ├── pillar-blog.md
│   ├── supporting-blog-01.md
│   ├── supporting-blog-02.md
│   ├── supporting-blog-03.md
│   ├── supporting-blog-04.md
│   └── supporting-blog-05.md
├── strategy/
│   ├── content-cluster-map.md
│   ├── internal-linking-strategy.md
│   └── local-seo-strategy.md
└── documentation/
    └── workflow-and-tools.md
```

## Prompt engineering techniques demonstrated

- **Role prompting:** Establishing the AI's SEO and content expertise.
- **Context prompting:** Providing consistent business, audience, service and location details.
- **Task decomposition:** Separating keyword research, intent mapping, outlining, article writing and strategy.
- **Structured output:** Specifying metadata, heading hierarchy, FAQs, tables, internal links and checklists.
- **Search-intent alignment:** Matching content to the likely purpose behind a query.
- **Localisation:** Incorporating Nashik context naturally without keyword stuffing.
- **Guardrails:** Preventing fabricated business claims, unsupported metrics and unsafe technical instructions.
- **Reusable prompt design:** Making the system adaptable to other service businesses.

## Quality, accuracy and responsible AI

AI-generated content should be treated as a draft requiring human review. Before publication:

- Verify technical HVAC information against reliable manufacturer documentation and applicable requirements.
- Have qualified HVAC professionals review technical advice where appropriate.
- Keep homeowner instructions within safe, manufacturer-permitted tasks.
- Verify real business details, services, locations, credentials, prices and terms.
- Validate keyword ideas with current search data before making claims about search demand.
- Check article originality, readability, usefulness, metadata and internal links.
- Do not invent testimonials, certifications, warranties, guarantees, rankings or performance statistics.

## Project limitations

- Nashik ClimateCare is fictional and used only as a portfolio case study.
- Keyword suggestions and search intent are qualitative planning outputs, not verified live metrics.
- No live website publication, Google Business Profile, search ranking, organic traffic, customer enquiry or conversion result is claimed.
- Repository-relative Markdown links are for project navigation and must be replaced with actual website URLs if published online.
- Content should be fact-checked and reviewed before being used by a real HVAC business.

## Final deliverables checklist

- [x] Reusable master SEO prompt system.
- [x] Keyword research and search-intent mapping.
- [x] SEO blog outline and generation prompts.
- [x] One pillar blog.
- [x] Five supporting blogs.
- [x] Content cluster map.
- [x] Internal-linking strategy.
- [x] Local SEO strategy.
- [x] Workflow and tools documentation.
- [x] GitHub repository organisation and README.

---

**Created for:** Future Interns – Task 03  
**Project:** SEO ContentCraft AI – Blog & Content Cluster Generator

*This repository demonstrates AI-assisted prompt engineering and SEO content planning. It does not claim real-world SEO performance.*

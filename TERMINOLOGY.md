# Terminology

What these words mean in the fields they come from. Many are used loosely, and sources disagree at the edges. Where a choice was made for this repo, it says so.

## Quick pick

| If the thing is... | Call it a... | Folder |
| --- | --- | --- |
| Ordered checks where you stop at the first match | Ladder (formally, a decision list) | `ladders/` |
| Qualities ranked by priority, where all of them count | Ladder | `ladders/` |
| Unordered qualities to judge something by | Criteria, or quality attributes | `criteria/` |
| Categories nested inside groups | Taxonomy | `taxonomies/` |
| Concepts linked by many kinds of relationship | Ontology | none yet |

## Umbrella terms

| Term | Meaning |
| --- | --- |
| **Mental model** | In psychology and UX, what a person believes about how something works, which they use to predict what it will do [1]. In popular writing, a catch-all that also covers frameworks [2]. |
| **Lens** | An informal term. One writer defines it as a brief, memorable depiction of a phenomenon that offers a particular way of looking at situations [3]. |
| **Framework** | A structure for working through a kind of problem or decision. Much of what gets called a "mental model" is really this [2]. |
| **Heuristic** | A rule of thumb: a practical method that is good enough rather than guaranteed optimal [4]. |

**Used here:** *lens* for anything in the repo. *Mental model* is the better-known popular term, but its stricter meaning is a belief in someone's head, not a written list.

## Ordered things

| Term | Meaning |
| --- | --- |
| **Ladder** | A metaphor, not a formal term. The rungs mean different things in different ladders. In Argyris's ladder of inference, they are steps in how people get from observation to action [5]. |
| **Decision list** | The formal name for "if this, stop here; else if that, stop here; else..." [6]. |
| **Fast-and-frugal tree** | The same idea in decision science: ranked questions, one per level, each with a possible exit [7]. |
| **Hierarchy of controls** | A well-known ranked list from workplace safety: eliminate, substitute, engineering controls, administrative controls, protective equipment. Options nearer the top are preferred [8]. |

**Used here:** *ladder* means the order of the rungs matters. There are two ways to use one:

- **Stop at the first match:** start at rung 1 and stop at the first rung that holds. This is a decision list.
- **Work through in priority order:** every rung counts, but earlier rungs come first.

## Unordered things

| Term | Meaning |
| --- | --- |
| **Criteria** | The standards something is judged by. |
| **Quality attributes** | The software term for qualities used to evaluate a system, such as usability. Also called non-functional requirements [9]. |
| **Rubric** | Criteria plus a description of each level of achievement and a way to score [10]. |

**Used here:** *criteria* for a list where every question applies and none outranks another. Rank them and they become a ladder.

## Sorting things

| Term | Meaning |
| --- | --- |
| **Category** | A group of things treated as alike. |
| **Categorization** | Grouping by likeness. Flexible: membership can shift with context [11]. |
| **Classification** | Sorting into defined classes. In the strict sense, a thing either belongs to a class or it does not [11]. |
| **Controlled vocabulary** | A fixed set of allowed terms. Taxonomies, thesauri and ontologies are often described as kinds of it [12]. |
| **Taxonomy** | A closed list of terms arranged in a hierarchy, used to describe and classify things [12]. |
| **Typology** | Types formed by combining more than one criterion at once, such as age and health [11]. |
| **Thesaurus** | A taxonomy plus preferred terms and related terms [12]. |
| **Ontology** | Concepts connected by many kinds of meaningful relationship, not only parent and child [12]. |
| **Chart of accounts** | The accounting term for a list of financial accounts grouped into categories, used to record transactions [13]. |

**Used here:** *taxonomy* for categories inside groups. *Ontology* would claim more than a two-level list contains. *Classification* is close, but it also names the act of sorting.

## Sources

1. [Nielsen Norman Group, Mental Models](https://www.nngroup.com/articles/mental-models/)
2. [Commoncog, The Mental Model FAQ](https://commoncog.com/the-mental-model-faq/)
3. [Dimitri Glazkov, Lenses, framings, and models](https://glazkov.com/2022/01/11/lenses-framings-and-models/)
4. [Wikipedia, Heuristic](https://en.wikipedia.org/wiki/Heuristic)
5. [Wikipedia, Chris Argyris](https://en.wikipedia.org/wiki/Chris_Argyris)
6. [Wikipedia, Decision list](https://en.wikipedia.org/wiki/Decision_list)
7. [Wikipedia, Fast-and-frugal trees](https://en.wikipedia.org/wiki/Fast-and-frugal_trees)
8. [NIOSH, Hierarchy of Controls](https://www.cdc.gov/niosh/hierarchy-of-controls/about/)
9. [Wikipedia, List of system quality attributes](https://en.wikipedia.org/wiki/List_of_system_quality_attributes)
10. [Wikipedia, Rubric (academic)](https://en.wikipedia.org/wiki/Rubric_(academic))
11. [ISKO Encyclopedia of Knowledge Organization, Classification](https://www.isko.org/cyclo/classification), which discusses Jacob (2004) on categorization and Marradi (1990) on typology
12. [Nielsen Norman Group, Taxonomy 101](https://www.nngroup.com/articles/taxonomy-101/)
13. [Wikipedia, Chart of accounts](https://en.wikipedia.org/wiki/Chart_of_accounts)

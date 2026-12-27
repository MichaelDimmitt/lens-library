# Terminology

What these words mean in the fields they come from. Many are used loosely, and sources disagree at the edges. Where a choice was made for this repo, it says so.

## Quick pick

| If the thing is... | Call it a... | Folder |
| --- | --- | --- |
| Ordered checks where you stop at the first match | Ladder (formally, a decision list) | `ladders/` |
| Qualities ranked by priority, where all of them count | Ladder | `ladders/` |
| Unordered qualities to judge something by | Criteria, or quality attributes | `criteria/` |
| A list made to be scored | Scorecard | `scorecards/` |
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

## Scoring things

| Term | Meaning |
| --- | --- |
| **Scorecard** | A list of criteria with a score for each. The word is used loosely, from golf to credit checks [14]. |
| **Weighted scoring** | Give each criterion a weight for how much it matters, multiply each score by its weight, and add them up. Formally, the weighted sum model [15]. |
| **Decision matrix** | A grid of options against criteria, with a rating in each cell [16]. |
| **Multiple-criteria decision analysis (MCDA)** | The field that studies decisions with several conflicting criteria [17]. |
| **Analytic hierarchy process (AHP)** | A way to work out the weights by comparing criteria two at a time [18]. |
| **Lexicographic ordering** | Strict priority: the top criterion decides, and the next one only breaks ties [19]. |
| **Segmentation** | Dividing people into meaningful groups, for example by demographics, behavior or needs [20]. Each group can have its own weights. |
| **Self-assessment** | Scoring yourself, or something of your own. |
| **Multi-rater feedback** | Collecting ratings of the same thing from several viewpoints, including your own. Also called 360-degree feedback, and mostly used for employee reviews [23]. |

**Ordered or not, a list can be scored.** What changes is how the scores combine:

| List | How to combine the scores |
| --- | --- |
| Bullets (criteria) | Every score counts the same. |
| Bullets with weights | Some scores count more. A high score can make up for a low one. |
| Numbers (ladder) | Earlier rungs come first. In the strict version, a high score lower down never makes up for a low one above it. |

**The order can change with the goal and the audience.** One UX scorecard method sets the importance of each quality by product: in games, desirability usually matters more than value, and in enterprise software it is usually the other way around [21]. The criteria stay the same and the order or weights move.

### Scoring when you are unsure

| Term | Meaning |
| --- | --- |
| **Fuzzy set** | A set where membership is a matter of degree, from 0 to 1, instead of yes or no [22]. |
| **Intuitionistic fuzzy set** | Gives two numbers: how much something belongs and how much it does not. They can add up to at most 1, and any gap is hesitation [22]. |
| **Pythagorean fuzzy set** | The same two numbers with a looser limit: their *squares* can add up to at most 1. The name comes from the resemblance to the Pythagorean theorem [22]. |

For example, a reviewer rates "Is it learnable?" as 0.6 yes and 0.7 no. That adds up to 1.3, so an intuitionistic fuzzy set can't hold it. The squares add up to 0.36 + 0.49 = 0.85, so a Pythagorean fuzzy set can. It leaves room for mixed or conflicting opinions that a single score would hide.

**Used here:** *scorecard* means a list made to be scored, with a place for each score. Fill in a copy for each thing you're judging, and say who scored it. The same scorecard can be filled in from different viewpoints: a customer can score their own visit to a coffee shop, and the owner can score the experience their shop gives. The gap between the two is worth a look. A ladder or criteria list can be turned into one by adding scores.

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
14. [Wikipedia, Scorecard](https://en.wikipedia.org/wiki/Scorecard)
15. [Wikipedia, Weighted sum model](https://en.wikipedia.org/wiki/Weighted_sum_model)
16. [Wikipedia, Decision matrix](https://en.wikipedia.org/wiki/Decision_matrix)
17. [Wikipedia, Multiple-criteria decision analysis](https://en.wikipedia.org/wiki/Multiple-criteria_decision_analysis)
18. [Wikipedia, Analytic hierarchy process](https://en.wikipedia.org/wiki/Analytic_hierarchy_process)
19. [Wikipedia, Lexicographic preferences](https://en.wikipedia.org/wiki/Lexicographic_preferences)
20. [Wikipedia, Market segmentation](https://en.wikipedia.org/wiki/Market_segmentation)
21. [UXmatters, The Four Elements of User Experience, Part IV](https://www.uxmatters.com/mt/archives/2013/11/more-than-usability-the-four-elements-of-user-experience-part-iv.php)
22. [Wikipedia, Fuzzy set](https://en.wikipedia.org/wiki/Fuzzy_set)
23. [Wikipedia, 360-degree feedback](https://en.wikipedia.org/wiki/360-degree_feedback)

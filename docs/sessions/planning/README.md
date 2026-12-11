# Planning and requirements

Some software-development life cycles have more phases than
the one we use in the Programming Formalisms menu
(e.g. `[Yuge and Badarch, 2023]`).
However, we do have lumped together 'Planning' and 'Requirement analysis'.
Here we discuss both of these phases.

## Planning

The planning stage 'describes the general objectives of the software
system to be developed, giving its requirements and technical
limitations in terms of functionality, performance, reliability,
and interfaces' `[Yuge and Badarch, 2023]`.

It has these three parts `[Yuge and Badarch, 2023]`:

- Problem definition
- Feasibility demonstration
- Develop a preliminary project development plan

## Requirement analysis

Even though in this course we do not give this phase its own
menu item, the requirement analysis is often ranked as the most
important phase of the software development life cycle (e.g.
`[Chakraborty et al., 2012]`
as it determines what 'success' means.

The requirements phase is consistently ranked as the most important stage of the software development lifecycle, because it establishes the contract between users and developers and determines whether every later phase succeeds or fails

The requirements are most often written down in
natural language `[Franch et al., 2023]`.
That same study did some review of its
own and concluded that the most often
observed problems are ambiguity,
incompleteness and inconsistency.
HIERO

## References

- `[Chakraborty et al., 2012]` Chakraborty, A., Baowaly, M. K., Arefin, A., & Bahar, A. N. (2012). The Role of Requirement Engineering in Software Development Life Cycle.

???- question "Summary"

    Here is the quote that states that the Requirements phase is the
    most important:

    > The Requirement Engineering (RE) is the most important phase
    > of the software development life cycle (SDLC).

- `[Franch et al., 2023]` Franch, X., Palomares, C., Quer, C., Chatzipetrou, P., & Gorschek, T. (2023). The state-of-practice in requirements specification: an extended interview study at 12 companies. Requirements Engineering, 28, 377-409. https://doi.org/10.1007/s00766-023-00399-7

???- question "Summary of `[Franch et al., 2023]`"

    This paper collected the practices used in companies.

    Natural language is by far the most common form in which
    requirements are written. Company-specific template
    are second.

    <!-- markdownlint-disable MD013 --><!-- Badges cannot be split up over lines, hence will break 80 characters per line -->

    Challenge              |[22]| [8]|[32]|[6] |[38]|[18]|[17]|[4] |[21]|[1] |[2]|[39]|This study
    -----------------------|----|----|----|----|----|----|----|----|----|----|---|----|----------
    Ambiguity              |    |    |    |    |    |    |    |  X |    |  X |   |  X |  X
    Incompleteness         |  X |  X |    |  X |    | X  |  X |    |    |  X |   |  X |  X
    Inconsistency          |    |    |    |  X |    |    |    |    |    |  X |   |  X |  X
    Lack of verifiability  |    |    |    |    |    |    |    |    |    |    |  X|    |  X
    Lack of traceability   |    |    |  X |    |    |    |    |  X |  X |  X |   |    |  X
    Level of detail        |    |    |    |    |    |    |    |    |    |    |   |    |  X
    Requirements reuse     |    |    |    |    |    |    |    |    |    |    |   |    |  X
    Short-term vision      |    |    |    |    |    |    |    |    |    |    |   |    |  X
    Team spreading         |    |    |    |    |    |    |    |    |    |    |   |    |  X

    <!-- markdownlint-enable MD013 -->

    
    That same study did some review of its
    own and concluded that the most often
    observed problems are ambiguity,
    incompleteness and inconsistency.

- `[Hofmann and Lehner, 2001]` Hofmann, Hubert F., and Franz Lehner.
  "Requirements engineering as a success factor in software projects."
  IEEE software 18.4 (2001): 58.

???- question "Summary"

    This looks like more of a popular paper than a research paper.

    Below is their table with best practices:

    Focus area| Best practice                                                                      | Cost of introduction | Cost of application | Key benefit
    ----------|------------------------------------------------------------------------------------|----------------------|---------------------|-------------------------------------------------------------
    Knowledge | Involve customers and users throughout RE                                          | Low                  | Moderate            | Better understanding of 'real needs'
    Knowledge | Identify and consult all likely sources of requirements                            | Low to moderate      | Moderate            | Improved requirements coverage 
    Knowledge | Assign skilled project managers and team members to RE activities                  | Moderate to high     | Moderate            | More predictable performance 
    Resources | Allocate 15 to 30 percent of total project effort to RE activities                 | Low                  | Moderate to high    | Maintain high-quality specification throughout the project 
    Resources | Provide specification templates and examples                                       | Low to moderate      | Low                 | Improved quality of specification 
    Resources | Maintain good relationships among stakeholders                                     | Low                  | Low                 | Better satisfy customer needs 
    Process   | Prioritize requirements                                                            | Low                  | Low to moderate     | Focus attention on the most important customer needs 
    Process   | Develop complementary models together with prototypes                              | Low to moderate      | Moderate            | Eliminate specification ambiguities and inconsistencies 
    Process   | Maintain a traceability matrix                                                     | Moderate             | Moderate            | Explicit link between requirements and work products 
    Process   | Use peer reviews, scenarios, and walk-throughs to validate and verify requirements | Low                  | Moderate            | More accurate specification and higher customer satisfaction 

    However, these recommendations, are not supported by its
    own findings, nor have references to the literature.
    Instead, it shows how much people and Requirement Engineering quality
    is observed.

- `[Yuge and Badarch, 2023]` Yuge, L., & Badarch, T. (2023).
  Research on Contemporary Software Development Life Cycle Models.
  American Journal of Computer Science and Technology, 6, 1-9.
  [DOI: `10.11648/j.ajcst.20230601.11`](https://doi.org/10.11648/j.ajcst.20230601.11)

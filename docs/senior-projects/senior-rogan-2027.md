# From Rules to Language Models: An Event- and Interest-Driven Agent-Based Model of Refugee Integration

**Students:** Joshua Rogan
**Supervisor:** Eric Araújo
**Term:** Spring 2027 to Fall 2027
**Status:** Planned

## Abstract

Every year, millions of people are forced to leave their homes and rebuild their lives in societies whose language, religion, and customs differ from their own. How well they integrate depends not only on their own efforts, but on the social ties they are able to form with the people around them. In a previous study (Curi, Nikolopoulos, and Araújo, 2019), we modeled refugee integration as an adaptive social network. Refugees entered a community-structured society as unconnected individuals, and their language skills and religiousness changed through homophily and social contagion. The model showed that most refugees integrate over time, but a part of them remains isolated, and that refugees adapt far more than the local population does. The model was also general: it relied on pseudo-empirical data and only two traits, and its society grew through abstract rules rather than through the places and occasions where people actually meet.

This project follows up on that work in two directions. First, it builds a richer model of society, combining growth mechanisms that reproduce the communities, clustering, and assortativity of real social networks (Toivonen et al., 2006) with a model in which ties form when people take part in the same events and share similar interests (Sun, Lin, and Xu, 2015). Second, it compares two ways of describing how agents behave: fixed rules, as in the original model, and agents driven by large language models (LLMs), which decide whom to meet and how to respond to others based on a persona. The student will (1) study the 2019 model and the literature on social network generation, refugee integration, and LLM-driven agents, (2) reimplement the original model as a baseline, (3) build the event- and interest-driven model of society, (4) extend the agents' traits beyond language and religiousness, for example with openness and extroversion, as the original paper suggested, (5) implement rule-based and LLM-driven versions of the refugee and local agents, and (6) run experiments comparing how each approach shapes integration, isolation, and the mutual adaptation of refugees and locals.

The final product is an agent-based model of refugee integration in which rule-based and LLM-driven agents can be compared on the same model of society, together with an assessment of what each approach reveals about the conditions under which refugees become part of a community.

## References

- Curi, F., Nikolopoulos, D., and Araújo, E. (2019). A Social Network Model for Integration of Refugees. SIMULTECH 2019, pp. 165-175. https://doi.org/10.5220/0007930601650175
- Toivonen, R., Onnela, J.-P., Saramäki, J., Hyvönen, J., and Kaski, K. (2006). A Model for Social Networks. Physica A. https://arxiv.org/abs/physics/0601114
- Sun, X., Lin, H., and Xu, K. (2015). A social network model driven by events and interests. Expert Systems with Applications 42(9), 4229-4238. https://doi.org/10.1016/j.eswa.2015.01.020

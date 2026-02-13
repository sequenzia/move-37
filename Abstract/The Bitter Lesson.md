# What is the Bitter Lesson in AI?

The [Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) is Richard Sutton’s observation that, over decades of AI research, general-purpose methods that scale with computation (search and learning on lots of data) consistently outperform approaches that rely on carefully hand-coding human knowledge about a domain. It is “bitter” because it implies that human insight and clever domain-specific structure usually matter less, in the long run, than simply building scalable learning and search systems and giving them enough compute.[^1_9][^1_10]

## Core idea

Sutton argues that most AI progress comes from methods that make minimal assumptions about the domain and instead exploit increasing computational power, such as large-scale reinforcement learning, gradient-based learning, and brute-force search. By contrast, systems that embed lots of handcrafted features, symbolic rules, or expert heuristics often win in the short term but hit performance ceilings as compute scales, eventually being overtaken by more generic, compute-hungry methods.[^1_10][^1_9]

## Historical examples

In board games like chess and Go, systems that relied on heavy expert knowledge and handcrafted evaluation functions were eventually surpassed by systems that used relatively simple search plus large-scale learning (e.g., Deep Blue-style search and later AlphaGo/AlphaZero with deep networks and self-play), which better exploited available hardware. Similar patterns occurred in speech recognition and computer vision, where manually engineered pipelines and feature extractors (e.g., rule-based phoneme systems, SIFT-style features) were overtaken by statistical models and deep neural networks trained on massive datasets.[^1_10]

## Implications for AI research

The lesson encourages researchers and engineers to prioritize methods that: scale smoothly with more data and compute, rely on generic optimization and representation learning, and can be applied across many domains with minimal redesign. It also suggests that investing large effort in intricate, domain-specific hacks may produce fragile systems that will likely be obsoleted once a more general, compute-scalable approach is tried.[^1_13][^1_15][^1_9]

## Common misunderstandings

The Bitter Lesson does not say that human insight is useless; rather, it suggests that human effort is usually better spent inventing more general algorithms, architectures, and training regimes than encoding detailed domain knowledge. It also does not imply that symbolic methods or interpretability are irrelevant, only that approaches which cannot continue to improve as hardware and data scale are likely to be left behind by those that can.[^1_12][^1_15][^1_9][^1_10]

<div align="center">⁂</div>

[^1_1]: https://arxiv.org/pdf/2309.12288.pdf

[^1_2]: http://arxiv.org/pdf/2205.15409.pdf

[^1_3]: https://arxiv.org/pdf/2104.12871.pdf

[^1_4]: https://arxiv.org/pdf/2206.09511.pdf

[^1_5]: http://arxiv.org/pdf/2410.09649.pdf

[^1_6]: http://arxiv.org/pdf/2502.07828.pdf

[^1_7]: https://pmc.ncbi.nlm.nih.gov/articles/PMC11269175/

[^1_8]: https://www.mdpi.com/2078-2489/10/2/51/pdf?version=1550568554

[^1_9]: http://www.incompleteideas.net/IncIdeas/BitterLesson.html

[^1_10]: https://en.wikipedia.org/wiki/Bitter_lesson

[^1_11]: https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf

[^1_12]: https://www.reddit.com/r/MachineLearning/comments/b179cs/d_the_bitter_lesson/

[^1_13]: https://www.oneusefulthing.org/p/the-bitter-lesson-versus-the-garbage

[^1_14]: https://www.lesswrong.com/posts/x5BFqov8rt2duhMvH/the-bitter-lesson-an-article-about-compute-vs-human

[^1_15]: https://www.johndcook.com/blog/2025/02/20/bitter-lesson/

[^1_16]: https://www.youtube.com/watch?v=MPWtR--nU0k

[^1_17]: https://news.ycombinator.com/item?id=21502660

[^1_18]: https://www.facebook.com/groups/developerkaki/posts/2632020217143875/


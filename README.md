# Certifying Knowledge Comprehension in LLMs

Project webpage for "Certifying Knowledge Comprehension in LLMs" by Isha Chaudhary, Vedaant V. Jain, and Gagandeep Singh.

## Abstract

Large Language Models (LLMs) are increasingly used to answer questions based on their learned knowledge. However, existing evaluation methods are limited by small test sets and do not provide formal guarantees. We introduce the first specification and certification framework for knowledge comprehension in LLMs, providing formal probabilistic guarantees for reliability. Our novel specifications use knowledge graphs to represent large distributions of knowledge comprehension prompts. Applying our framework to precision medicine and general question-answering, we reveal previously unrecognized vulnerabilities in state-of-the-art LLMs due to natural noise in prompts. Our certification framework establishes performance hierarchies among LLMs, providing quantitative certificates with high-confidence bounds on performance. This approach significantly advances rigorous assessment of LLMs' knowledge comprehension capabilities.

## Setup

This website is built using Jekyll and Bulma CSS framework. To run it locally:

1. Install Jekyll and Ruby dependencies:
   ```
   gem install bundler jekyll
   bundle install
   ```

2. Serve the site locally:
   ```
   bundle exec jekyll serve
   ```

3. Navigate to `http://localhost:4000` to view the site.

## Placeholder Images

The repository currently contains placeholder images that should be replaced with actual figures from the paper:

- `static/images/overview_placeholder.png`
- `static/images/methodology_placeholder.png`
- `static/images/results_placeholder.png`

## License

This website template is based on the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template), which is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).
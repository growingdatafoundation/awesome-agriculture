# Contributing Guidelines

Know another awesome API, project, library, app, or tool that is missing from this list? Open a pull request or file an issue. Everyone's contributions are always welcome!

## Guidelines

- Add one resource link per contribution pull request. Keep maintenance and formatting changes separate from new suggestions. Maintainers may consolidate already reviewed suggestions and related cleanup into a clearly documented maintenance PR.
- Use this format:
  `- [project-name](https://example.com/) - A short, factual description.`
- Link to the official repository or project website, not a mirror, a re-upload or a third-party page about it. The resource must meet the [licence requirements](#licence-requirements); state its licence in your pull request.
- Search the existing list, issues, and pull requests before suggesting a resource to avoid duplicates.
- Put the resource in the most relevant section and sort entries alphabetically by their displayed names, ignoring case.
- Put country and location-specific reference datasets under the appropriate country in **Datasets > Regional Data**. Keep research datasets and broadly applicable collections under **Research and General Data**.
- Add a section only if needed. Match the existing Markdown heading levels, add a short description, and update the table of contents.
- Keep descriptions concise and accurate. Identify projects that are in development and distinguish local functionality from optional hosted or paid services.
- Verify that links work and still point to the intended project. Prefer a current official destination over an outdated redirect.
- Check spelling and grammar, and remove trailing whitespace.
- Pull requests that remove or restructure existing entries must explain each removal.
- Say if you are the author of the resource, or work for or are paid by the organisation behind it. Self-submissions are welcome when disclosed.
- AI tools may help you write a contribution, but a person must check the entry and answer review questions. Pull requests opened or followed up by an automated agent without that are closed.

## Licence requirements

- **Software** must be released under an [OSI-approved](https://opensource.org/licenses) or [FSF-approved](https://www.gnu.org/licenses/license-list.html) free and open source licence, or a Creative Commons non-commercial licence ([CC BY-NC](https://creativecommons.org/licenses/by-nc/4.0/) or [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)), with a licence file in the repository.
- **Datasets** must state their sources and use an open data licence: [CC0](https://creativecommons.org/publicdomain/zero/1.0/), [CC BY](https://creativecommons.org/licenses/by/4.0/), [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/), [ODbL](https://opendatacommons.org/licenses/odbl/), public domain, or the non-commercial [CC BY-NC](https://creativecommons.org/licenses/by-nc/4.0/) and [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- **Non-commercial licences are welcome.** Ruling out commercial use is a fair restriction with legitimate reasons, such as protecting community work from corporate capture. These entries carry a "non-commercial" badge so users can see the terms at a glance.
- **No-derivatives licences** (CC BY-ND, CC BY-NC-ND) are not accepted, because they don't allow anyone to adapt or build on the work.
- **Websites and communities** must be about open source projects or open data. A free website, a free tier or a free trial alone does not make a resource open.
- **The licence must be clear.** If GitHub can't detect it (for example a custom or dual-licence file), name the licence for each part in your pull request.

Entries added before these requirements are kept for now. Those without a detectable licence are marked "no licence" on [awesome-agriculture.gdf.org.au](https://awesome-agriculture.gdf.org.au/), and each gets a public licence review issue. Entries still without an open licence on 9 May 2027 are removed. Existing entries are also checked against [What we don't accept](#what-we-dont-accept) in the same review, and any that fail are removed in the same public pull request. If you maintain one of them, adding a licence file is the quickest fix; if the licence is stated elsewhere, say so in its issue.

## What we don't accept

Maintainers close these pull requests with a short pointer to this section, without a detailed discussion:

- **Proprietary products and paid services**, including closed hosted services and APIs with a free tier or free trial. An open source project that also sells hosting, support or a paid tier is welcome, as long as the software itself meets the licence requirements, is usable without paying, and the entry links to its source code. A catalogue, listing or demo repository for a closed service doesn't count.
- **Promotion and link building:** entries whose main purpose is to send traffic to a commercial, affiliate-funded or ad-funded site, including links, embeds or attribution requirements that point there. A repository whose homepage and README mainly point to the author's own site, or that mostly repeats tools or content offered there, counts as promotion even if it is openly licensed.
- **Placeholder and generated repositories:** a repository created mainly to pass the licence check or to be listed, such as a single page or file wrapped around a commercial site, or a set of generated formulas, data files or plugins with no history or use beyond the submission.
- **Bulk submissions:** the same or similar resources, including your own projects, submitted across many lists at once, or several near-identical pull requests.
- **Repackaged public statistics:** copies or reformatted extracts of government or institutional statistics. Link the official source instead. A compiled dataset qualifies when it adds real work of its own (cleaning, harmonisation across sources, a long consistent series) and is useful without a companion website.
- **Thin wrappers and formula collections:** small libraries, calculators or plugins that wrap another public API or a handful of standard formulas. List the underlying service or data instead, unless the project is substantial and documented on its own merits. Official, openly licensed clients and code examples for farm machinery, sensor and weather data APIs are fine, because they help farmers and developers get at that data.
- **Automated pull requests and comments:** agent-run submissions, templated follow-ups and repeated pings. One polite follow-up after two weeks is fine.
- **Out-of-scope resources:** general calculators, gardening tips or lifestyle content without a clear link to agriculture, farming or food systems.

A closed pull request can be resubmitted once the reason is fixed, for example after an open licence is added. Don't reopen it or resubmit it unchanged.

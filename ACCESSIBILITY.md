# Accessibility statement

Lowdit builds open-source tools for a more accessible, sustainable and
maintainable web. Accessibility is a baseline for us, not an afterthought:
we would rather ship a smaller, plainer interface that works for everyone
than a richer one that leaves people out.

This statement applies to every repository in the Lowdit organization. A
project that needs to say something more specific — a different supported
environment, a known barrier in its own interface — can add its own
`ACCESSIBILITY.md`; that file then takes precedence for that project.

## Our priorities

- **The critical path first.** Reading the page, finding the content,
  completing the main task, and reporting a problem.
- **Plain language.** Clear headings, descriptive links, no jargon where a
  common word will do.
- **Honest claims.** We describe what we have tested and what we have not.
  We do not claim conformance to a standard unless a project's own
  statement gives the scope, the date, the method and the evaluator.

## Supported environments

We aim to support the current and previous major versions of Firefox,
Chrome, Safari and Edge, on desktop and mobile, with:

- keyboard only,
- screen readers and other assistive technologies,
- zoom up to 200% and text-only enlargement,
- reduced motion and high-contrast preferences.

Some of this is covered by automated checks. Manual testing with assistive
technologies is still limited — see the next section.

## Known limitations

- **No verified conformance audit yet.** No Lowdit project currently holds
  a WCAG 2.2 conformance audit. Automated checks (axe, Lighthouse and
  similar) catch only a fraction of barriers and are not a conformance
  claim.
- **Screen reader testing is not yet part of every release.** It happens on
  the projects where it matters most, and not systematically elsewhere.
- **Some documentation and generated examples have not been reviewed.**
  Templates, issue forms and demo sites inherited from older versions may
  still contain barriers.
- **Projects under active development move faster than this statement.**
  Where an interface changes, the statement may lag behind it.

Barriers reported by users take priority over this list: if something is
missing here and blocks you, please tell us.

## Reporting an accessibility barrier

Open an issue on the repository where you found the barrier, and add the
**`accessibility`** label (new Lowdit repositories include it by default).
A useful report mentions:

- the task you were trying to do,
- the page or screen where it failed,
- your browser and operating system,
- the assistive technology or setting you use, if any,
- what you expected and what happened instead.

Screenshots or recordings are welcome but optional. You never need to
disclose a disability, justify your needs, or prove that a barrier is real.

If GitHub itself is the barrier, or if you would rather not open a public
issue, email **bertrand.keller@gmail.com** with the same information.

## What happens next

- We acknowledge a report within **5 working days**.
- We triage it, and the maintainers assign or confirm its severity — you do
  not have to rate it yourself.
- We share a workaround when one exists, and say so when we cannot fix
  something soon.
- We keep the issue open until a fix ships and, where possible, until you
  can confirm it works for you.

We do not promise fixed timelines. We do promise not to close a barrier
report as "won't fix" without an explanation.

## For contributors

Changes to templates, styles or content are expected to:

- start from semantic HTML, with headings in order and landmarks in place,
- work with the keyboard alone, with a visible focus indicator,
- work at 200% zoom and with text enlarged,
- not rely on colour alone to carry meaning,
- respect `prefers-reduced-motion` and other user preferences,
- give every image and control a meaningful accessible name.

When a change affects output, show the before and after with the relevant
settings enabled. Coding agents contributing to a Lowdit repository are
held to the same expectations: run the project's checks, and state clearly
what you could not verify rather than assuming it works.

## Ownership and maintenance

This statement is maintained by [@bertrandkeller](https://github.com/bertrandkeller),
the Lowdit maintainer. It is reviewed when our practices change and at
least twice a year. Its history is public in this repository.

Suggestions to improve the statement itself are welcome: open an issue
here, or send a pull request.

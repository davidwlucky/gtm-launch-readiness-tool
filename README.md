# GTM Launch Readiness Tool

An interactive go/no-go scorecard for product launches, based on Amazon's Working Backwards (PR/FAQ) method.

**Live version:** https://davidwlucky.github.io/gtm-launch-readiness-tool/

**Background article:** [Why the Best GTM Teams Write the Press Release First](https://cloudscale-gtm-launch-blog.netlify.app/)

## The problem

Launch checklists usually track activity, so a high completion percentage can hide one missing item that should stop the launch, such as legal sign-off. This tool weights each task and treats the critical ones as gates. If any gate is open, the answer is No-Go, whatever the overall score.

## How it works

The tool covers seven phases:

| Phase | Focus |
| --- | --- |
| 0 | Working Backwards: press release, FAQ, vision and MVP decision |
| 1 | Pre-launch planning |
| 2 | Systems and operations |
| 3 | GTM execution |
| 4 | Sales and support |
| 5 | Launch day |
| 6 | Post-launch review |

Each task has a weight from 1 to 3 and a status. "In progress" earns half credit. "Complete" and "N/A" earn full credit.

| Verdict | Rule |
| --- | --- |
| Go | All gates closed and a score of 90% or higher |
| Caution | All gates closed and a score of 65% to 89% |
| No-Go | Any gate open, or a score below 65% |

A toggle switches between a full launch (80 tasks) and an MVP launch (84 tasks). Both have 19 gates.

## Use it

Open the [live version](https://davidwlucky.github.io/gtm-launch-readiness-tool/), or download this repository and open `index.html` in a browser. There is nothing to install.

Your progress is saved in your browser, so it survives a refresh. It isn't shared with other people or devices, and **Reset** clears it.

A blank spreadsheet version, with owners, due dates and a decision log, is in [`docs/`](docs/product-launch-master-checklist.xlsx).

## How it was built

I designed the framework, phases and gates from my experience launching cloud, security and SaaS products, and built the tool with help from Claude, Anthropic's AI assistant. It is plain HTML, CSS and JavaScript in one file.

## Sources

The method draws on:

- Amazon's Working Backwards process
- AWS Prescriptive Guidance
- Launch material from Gartner and Product School
- Anonymized product launches using agile methodology, and Minimum Viable Product (MVP) launches, in the cloud and SaaS domains

This project is not affiliated with or endorsed by Amazon, AWS, Gartner or Product School.

## Author

David W. Lucky, [CloudScale Advisory](https://cloudscaleadvisory.com/) · [LinkedIn](https://www.linkedin.com/in/davidlucky/)

## License

[MIT](LICENSE)

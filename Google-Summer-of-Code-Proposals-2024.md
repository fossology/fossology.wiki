Welcome to the main page for all GSoC 2023 related information.

## Intro

We from the fossology project would like to apply for GSoC. Please see two main
resources for finding out more FOSSology in general:

- https://www.fossology.org
- https://fossology.github.io/gsoc/

Meetings: Checkout the [Meetings table](https://github.com/fossology/fossology/wiki/Google-Summer-of-Code-Proposals-2023#gsoc-2023-meetings-table)

## Interested in Application? - Getting Grip

If you are interested in an application - great! We encourage your application. So the question is how to get started with the topic, just a few points:

- Check https://www.fossology.org and these Github pages https://github.com/fossology/fossology/wiki
- Maybe check some initial intro at https://github.com/fossology/fossology/wiki/New-at-FOSSology%2C-You-Could-...
  - https://www.fossology.org/get-started/basic-workflow/
  - https://www.fossology.org/get-started/basic-training/
  - https://fossology.github.io/
- Try to install fossology, either using vagrant or docker
  - ~~Check out our YouTube video for installation from source: https://youtu.be/q12KwmPYZG4 (Outdated)~~
- Read the proposed topics
- Use the mailing list fossology-devel@fossology.org or contact proposed mentors for further steps
- [Slack invite link](https://join.slack.com/t/fossology/shared_invite/enQtNzI0OTEzMTk0MjYzLTYyZWQxNDc0N2JiZGU2YmI3YmI1NjE4NDVjOGYxMTVjNGY3Y2MzZmM1OGZmMWI5NTRjMzJlNjExZGU2N2I5NGY)
- [GitHub discussion](https://github.com/fossology/fossology/discussions/2663)
- If you are interested in trying to make contributions, see out issues with the label [good first issue](https://github.com/fossology/fossology/contribute). Maybe you could sort out the workflow and make a first pull request.

## Examples from past programs

In 2020, we were awarded seven slots, please see here what was the result of it:

- Ayush and Kaushlendra's work on the [Atarashi](https://github.com/fossology/atarashi) license scanner and [Nirjas](https://github.com/fossology/Nirjas)
  - https://github.com/hastagAB/GSoC-2020
  - https://github.com/Kaushl2208/GSoC-2020
- Darshan's work on Dashboard: https://github.com/darshank15/GSoC_2020_FOSSOlogy/wiki

Also - very much fun - There are some YouTube videos created:

- Ayush made a YouTube video / interview style of his experience: https://youtu.be/C8f_etew-yc
- Hypnos invited Darshan for an interview: https://youtu.be/_KbQ83JK7Q0

In 2021, the GSoC program awarded the fossology project with 7 slots. It was a lot bigger and a lot of fun for 2021, a dedicated page has been set up. Please see the GSoC works [here](../2021/index.md).

From this page you can also get an idea about the work being carried out: check the weekly reporting, [for example for the UI project](../2021/ui).

You can check out our GSoC 2022 projects with 8 slots. The dedicated page can be found [here](../2022/index.md).

You can check out our GSoC 2023 projects with 5 slots. The dedicated page can be found [here](https://fossology.github.io/gsoc/docs/2023)

## Mentors

Interested in becoming a mentor? Please reach out to us!

#### Proposals so far:

- [Anupam Ghosh](https://github.com/ag4ums)
- [Avinal Kumar](https://github.com/avinal)
- [Ayush Bhardwaj](https://github.com/hastagAB)
- [Gaurav Mishra](https://github.com/GMishx)
- [Kaushlendra Pratap](https://github.com/Kaushl2208)
- [Shaheem Azmal M MD](https://github.com/shaheemazmalmmd)
- [Vivek Kumar](https://github.com/viv9k)
- Katharina Ettinger
- [Sahil Jha](https://github.com/sjha2048)

## Topic Proposals

Please reach out to us to add more proposals for GSoC-2024.

Currently, discussion happening on https://github.com/fossology/fossology/discussions/2663

## Topic Proposals from 2023

1. [Improving FOSSology CI scanner image](#Improving-FOSSology-CI-scanner-image)


### Improving FOSSology CI scanner image

**Goal:**: Enhancing current scanner image with new reports and features
As a fun project, FOSSology started combining scanners in a simple and small Docker image which can be run on CI providers. The image is currently capable of understanding build environment (GitLab/GitHub Actions/Travis) and use their API's to fetch diff of a branch or scan the complete repo. The capabilities of image include license scanning with Nomos and ojo scanners, copyright and keyword scanning with respective scanners. The image makes use of a Python script to perform all the tasks.

1. The integration with GitHub Actions can be improved by reporting line number where a license violation is found.
2. Allowing user to provide a different list of Keywords for scanning (currently stored at `/usr/local/share/fossology/keyword/agent/keyword.conf`).
3. Improving on [whitelist format](https://github.com/fossology/fossology/wiki/FOSSology-scanners-in-CI#explanation) with feature to provide it from other sources, currently it is read from a file which is expected to be in the root of repo being scanned.
4. Ability to download a dependency for scan (path provided at pipeline trigger).

Additionally, the JSON output of nomos needs to be enhanced providing highlight and line information in the output.

| Category | Rating |
| :-- | :-- |
| Low Hanging Fruit | - |
| Risk/Exploratory | ** |
| Fun/Periphial | *** |
| Core Development | ** |
| Project Infrastructure | *** |
| Project size | Large |
| Preferred contributor | Student/Professional |
| Skills needed | Docker, Python |



# GSOC 2023 Meetings Table

To coordinate work, we have had regular meetings for the different topics open for the community.

| Topic(s) | Timings | Meeting link | ICS |
| :--- | :--- | :---: | :--- |
| General Meeting | TBD | TBD |
| - | - | - | - |
| Project 1 | TBD | TBD |
Since early 2022, we've been keeping a log of changes to the code running on our production server within pull requests where we merge changes into our Production branch. Here is a list of links to these pull requests, including the date on which they were merged (in most cases, this should be the day the code was deployed to the Production server).

For each PR, a non-exhaustive list of significant changes (affecting the structure of the codebase, having implications for the data in the database, updates to version numbers for dependencies, etc.) is included as a sublist. (under construction)

- [2024 Jan 11](https://github.com/DDMAL/CantusDB/pull/1232) - changes went live 2024 Jan 11, 15h00ET
- [2023 Dec 08](https://github.com/DDMAL/CantusDB/pull/1196) - changes went live 2023 Dec 8, 14h45ET
- [2023 Nov 24](https://github.com/DDMAL/CantusDB/pull/1146)
- [2023 Oct 23](https://github.com/DDMAL/CantusDB/pull/1082)
- [2023 Sep 26](https://github.com/DDMAL/CantusDB/pull/1061)
- [2023 Sep 24](https://github.com/DDMAL/CantusDB/pull/1027)
- [2023 Aug 30](https://github.com/DDMAL/CantusDB/pull/1009)
- [2023 Aug 14](https://github.com/DDMAL/CantusDB/pull/955)
- [2023 Aug 04](https://github.com/DDMAL/CantusDB/pull/922)
  - in `docker-compose.yml`, `restart: always` policy added for all containers
  - `<meta name="robots" content="noindex">` removed from templates, allowing crawling by search engines
- [2023 Jul 28](https://github.com/DDMAL/CantusDB/pull/898) (no changelog actually present - see PR merged 2023 July 25, below)
  - Article model: timestamps automatically updated for `date_created` and `date_updated`
  - script added to sync Sources' `date_created`
  - migrations folder removed from `.gitignore` - we started including migrations in PRs following this point
- [2023 Jul 25](https://github.com/DDMAL/CantusDB/pull/881) (it seems these changes were not applied on the Production server until ~2023 July 28)
- 2023 Jul 24 (milestone: launch of NewCantus)
- [2023 Jul 20](https://github.com/DDMAL/CantusDB/pull/866)
- [2023 Jul 18](https://github.com/DDMAL/CantusDB/pull/831)
- [2023 Jun 20](https://github.com/DDMAL/CantusDB/pull/752)
  - Django Debug Toolbar configured to only be available in Development project environment
  - dummy users that had been created for Indexers were given unusable passwords
  - existing users, who had previously been given a set, insecure password, were given long, randomly-generated passwords
- [2023 Jun 05](https://github.com/DDMAL/CantusDB/pull/549)
  - Django version bumped from 4.0.9 to 4.1.7
  - asgiref version bumped from 3.5.0 to 3.5.2
  - Django Debug Toolbar added
- [2023 Feb 10](https://github.com/DDMAL/CantusDB/pull/474)
  - on BaseChant model, `sequence` field renamed `s_sequence`, and `sequence_number` field renamed `c_sequence`
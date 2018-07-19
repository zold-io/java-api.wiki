# [Milestone `1.0`](https://github.com/zold-io/java-api/milestone/1)

## Scope Status
1. Parse wallets [10%]
2. Network in JSON file [none]
3. Fetch wallets from network [none]
4. Merge wallets [none]
5. Make payments [none]
6. Pay taxes [none]
7. Push wallets to network [4%]

## Issues
1. Few DEVs. Only 2 PRs merged in the last 7 days. Sent out a new hiring notification.

## Risks
1. [Whitepaper](https://papers.zold.io/wp.pdf) and [ruby Zold API](https://github.com/zold-io/zold) are not yet stable, as evidenced by the "pre-alpha release" warning in https://www.zold.io/
2. The [cactoos-http](https://github.com/yegor256/cactoos-http) project might not obtain the resources to reach maturity, or may not reach maturity for some other reason.
3. Our bottleneck will be reading/writing our local database file. We might not be able to manage a "heavy" throughput.

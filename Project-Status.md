# [Milestone `1.0`](https://github.com/zold-io/java-api/milestone/1)

## Scope Status
1. Parse wallets [95%]
2. Network in JSON file [none]
3. Fetch wallets from network [none]
4. Merge wallets [10%]
5. Make payments [70%]
6. Pay taxes [5%]
7. Push wallets to network [4%]

## Issues
1. Not enough funding

## Risks
1. [Whitepaper](https://papers.zold.io/wp.pdf) and [ruby Zold API](https://github.com/zold-io/zold) are not yet stable, as evidenced by the "pre-alpha release" warning in https://www.zold.io/
2. The [cactoos-http](https://github.com/yegor256/cactoos-http) project might not obtain the resources to reach maturity, or may not reach maturity for some other reason.
3. Our bottleneck will be reading/writing our local database file. We might not be able to manage a "heavy" throughput.

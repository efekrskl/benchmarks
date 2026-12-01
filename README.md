<div align="center"> <a href="https://fastify.dev/">
    <img
      src="https://github.com/fastify/graphics/raw/HEAD/fastify-landscape-outlined.svg"
      width="650"
      height="auto"
    />
  </a>
</div>

<div align="center">

[![CI](https://github.com/fastify/fastify/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/ci.yml)
[![Package Manager
CI](https://github.com/fastify/fastify/actions/workflows/package-manager-ci.yml/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/package-manager-ci.yml)
[![Web
site](https://github.com/fastify/fastify/actions/workflows/website.yml/badge.svg?branch=main)](https://github.com/fastify/fastify/actions/workflows/website.yml)
[![neostandard javascript style](https://img.shields.io/badge/code_style-neostandard-brightgreen?style=flat)](https://github.com/neostandard/neostandard)
[![CII Best Practices](https://bestpractices.coreinfrastructure.org/projects/7585/badge)](https://bestpractices.coreinfrastructure.org/projects/7585)

</div>

<div align="center">

[![NPM
version](https://img.shields.io/npm/v/fastify.svg?style=flat)](https://www.npmjs.com/package/fastify)
[![NPM
downloads](https://img.shields.io/npm/dm/fastify.svg?style=flat)](https://www.npmjs.com/package/fastify)
[![Security Responsible
Disclosure](https://img.shields.io/badge/Security-Responsible%20Disclosure-yellow.svg)](https://github.com/fastify/fastify/blob/main/SECURITY.md)
[![Discord](https://img.shields.io/discord/725613461949906985)](https://discord.gg/fastify)
[![Contribute with Gitpod](https://img.shields.io/badge/Contribute%20with-Gitpod-908a85?logo=gitpod&color=blue)](https://gitpod.io/#https://github.com/fastify/fastify)
![Open Collective backers and sponsors](https://img.shields.io/opencollective/all/fastify)

</div>

<br />

# TL;DR

* [Fastify](https://github.com/fastify/fastify) is a fast and low overhead web framework for Node.js.
* This package shows how fast it is compared to other JS frameworks: these benchmarks do not pretend to represent a real-world scenario, but they give a **good indication of the framework overhead**.
* The benchmarks are run automatically on GitHub actions, which means they run on virtual hardware that can suffer from the "noisy neighbor" effect; this means that the results can vary.
* For metrics (cold-start) see [metrics.md](./METRICS.md)

# Requirements

To be included in this list, the framework should captivate users' interest. We have identified the following minimal requirements:
- **Ensure active usage**: a minimum of 500 downloads per week
- **Maintain an active repository** with at least one event (comment, issue, PR) in the last month
- The framework must use the **Node.js** HTTP module

# Usage

Clone this repo. Then

```
node ./benchmark [arguments (optional)]
```

#### Arguments

* `-h`: Help on how to use the tool.
* `bench`:  Benchmark one or more modules.
* `compare`: Get comparative data for your benchmarks.

> Create benchmark before comparing; `benchmark bench`

> You may also compare all test results, at once, in a single table; `benchmark compare -t`

> You can also extend the comparison table with percentage values based on fastest result; `benchmark compare -p`
# Benchmarks

* __Machine:__ linux x64 | 4 vCPUs | 15.3GB Mem
* __Node:__ `v24.23.0`
* __Run:__ Tue Dec 01 2026 15:17:50 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| 0http                    | 4.4.0    | ✓      | 156988.8   | 5.87         | 28.00         |
| restana                  | v5.2.0   | ✓      | 154483.2   | 5.92         | 27.55         |
| node-http                | v24.23.0 | ✗      | 149209.6   | 6.28         | 26.61         |
| polka                    | 0.5.2    | ✓      | 148236.8   | 6.35         | 26.44         |
| connect                  | 3.7.0    | ✗      | 141971.2   | 6.54         | 25.32         |
| micro                    | 10.0.2   | ✗      | 135791.2   | 6.85         | 24.22         |
| fastify                  | 5.12.8   | ✓      | 135172.8   | 6.90         | 24.23         |
| connect-router           | 2.3.0    | ✓      | 130848.8   | 7.10         | 23.34         |
| h3                       | 1.15.11  | ✗      | 125352.0   | 7.51         | 22.35         |
| h3-router                | 1.15.11  | ✓      | 120513.6   | 7.82         | 21.49         |
| hono                     | 4.13.23  | ✓      | 119374.4   | 7.88         | 19.58         |
| koa                      | 3.3.0    | ✗      | 103619.2   | 9.17         | 18.48         |
| adonisjs                 | 7.8.1    | ✓      | 97768.0    | 9.65         | 17.44         |
| koa-router               | 14.0.0   | ✓      | 95860.8    | 9.86         | 17.10         |
| express                  | 5.3.0    | ✓      | 81614.4    | 11.85        | 14.56         |
| hapi                     | 21.4.14  | ✓      | 80507.2    | 12.02        | 14.36         |
| microrouter              | 3.1.3    | ✓      | 75094.4    | 12.84        | 13.39         |
| srvx                     | 0.10.1   | ✗      | 73635.2    | 13.07        | 14.32         |
| express-with-middlewares | 5.3.0    | ✓      | 64906.0    | 14.90        | 24.14         |
| fastify-big-json         | 5.12.8   | ✓      | 21604.4    | 45.77        | 248.59        |
| trpc-router              | 11.35.1  | ✓      | 19767.9    | 50.07        | 4.51          |
| restify                  | 11.1.0   | ✓      | N/A        | N/A          | N/A           |
| whatwg-node-server       | 0.10.18  | ✗      | N/A        | N/A          | N/A           |

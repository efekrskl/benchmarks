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

* __Machine:__ linux x64 | 4 vCPUs | 15.6GB Mem
* __Node:__ `v24.24.0`
* __Run:__ Fri Jan 01 2027 06:15:28 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| 0http                    | 4.4.0    | ✓      | 74286.4    | 12.89        | 13.25         |
| h3                       | 1.15.11  | ✗      | 68097.2    | 14.11        | 12.14         |
| restana                  | v5.2.0   | ✓      | 67098.8    | 14.41        | 11.97         |
| h3-router                | 1.15.11  | ✓      | 64208.0    | 15.08        | 11.45         |
| node-http                | v24.24.0 | ✗      | 60482.4    | 16.06        | 10.79         |
| connect                  | 3.7.0    | ✗      | 59572.0    | 16.26        | 10.62         |
| fastify                  | 5.12.10  | ✓      | 58060.0    | 16.72        | 10.41         |
| polka                    | 0.5.2    | ✓      | 57907.2    | 16.77        | 10.33         |
| micro                    | 10.0.2   | ✗      | 56544.0    | 17.20        | 10.08         |
| connect-router           | 2.3.0    | ✓      | 53480.0    | 18.18        | 9.54          |
| hono                     | 4.13.28  | ✓      | 45830.4    | 21.33        | 7.52          |
| adonisjs                 | 7.8.1    | ✓      | 42258.4    | 23.16        | 7.54          |
| koa                      | 3.3.1    | ✗      | 40233.0    | 24.37        | 7.18          |
| express                  | 5.3.0    | ✓      | 35736.6    | 27.45        | 6.37          |
| hapi                     | 21.4.15  | ✓      | 35182.4    | 27.93        | 6.27          |
| koa-router               | 14.0.0   | ✓      | 34550.0    | 28.45        | 6.16          |
| srvx                     | 0.10.1   | ✗      | 31691.4    | 31.04        | 6.17          |
| microrouter              | 3.1.3    | ✓      | 30334.0    | 32.46        | 5.41          |
| express-with-middlewares | 5.3.0    | ✓      | 29459.2    | 33.43        | 10.96         |
| fastify-big-json         | 5.12.10  | ✓      | 16745.0    | 59.19        | 192.65        |
| trpc-router              | 11.37.2  | ✓      | 12950.4    | 76.62        | 2.95          |
| restify                  | 11.1.0   | ✓      | N/A        | N/A          | N/A           |
| whatwg-node-server       | 0.10.18  | ✗      | N/A        | N/A          | N/A           |

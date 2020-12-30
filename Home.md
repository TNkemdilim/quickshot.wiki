# Screenshot Service

A dead-simple service to screenshot URL and send to your email easily.

## Design Goals

- **Low memory footprints:** Chromium instance is shipped to capture screenshot, but it's ensured that **only one** Chrome instance exists throughout the service's lifetime, irrespective of the number of screenshot workers that are running.
- **Scalability:** Handles over 1000reqs/s. See [benchmarks](#benchmarks) for more info.
- **Reliabilty:** Chromium instance has been designed such that it can automatically be restarted on any form of crash, without obstructing screenshot jobs in the queue. If any error happens during screenshot, it is automatically recheduled and processed at a later time.
- **Portability:** Application is shipped in containers and instances can easily be scaled up or down.
- **Monitoring:** Metrics are currently scrapped with Prometheus. See [available metrics](#monitoring) supported.

## General Overview

Screenshoting webpages can turn out to be a very expensive operation to perform in realtime, especially for webpages with heavy assets.

As a workaround, the following operations are performed:

- Schedule a screenshot job via Rest API
- Job gets added to a Bull Queue.
- Worker picks up job
- Check if screenshot for URL already exists in cache (if yes, simply )
- & screenshots URL.
- Screenshot gets uploaded to a cloud storage (Cloudinary).
- Screenshot is then
- ueues screenshot jobs, and spins up a new chrome tab to screenshot, and on success, service takes another approach of solving the problem.

When a request to screenshot a service is make via API call, the request is automatically scheduled as a backgrounf job to a [worker queue]().

In parallel, screenshot jobs are picked, screenshoted, and if successful, sends the screenshot URL to the email specified.

> To configure the number of worker instance that can run in parallel, simply modify the concurrency value in the [`ScreenshotAndMailJob`](./src/jobs/screenshot-and-mail.job.ts).

## Architecture

### Design Pattern

This service heavily relies on dependency injection, and all IOC declarations can be found [here](./src/ioc). To register:

- **Services:** see [`services.ioc.ts`](./src/ioc/services.ioc.ts)
- **Controllers:** see [`controller.ioc.ts`](./src/ioc/controller.ioc.ts)

## Queues

### Screenshot Worker

The screenshot worker was designed service was designed to reduce memory footprints of the overall application, especially with the

### Monitoring

All metrics are currently captured via prometheus, and is exposed via the `GET /metrics` endpoint.

The following metrics are currently been scrapped:

- `url_screenshots`: Captures status of URL screenshots (`success`, `failure`, `invalid`).

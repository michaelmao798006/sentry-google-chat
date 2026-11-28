# Changelog

## 1.0.0 (2026-11-28)


### Features

* add entrypoint, pino logger, and Sentry self-instrumentation ([034f01a](https://github.com/michaelmao798006/sentry-google-chat/commit/034f01a71a1cdf30eb67ff360f441eee958a3061))
* add env config loader with Zod validation ([fa541be](https://github.com/michaelmao798006/sentry-google-chat/commit/fa541be7934172630a57133b5023093f0aaa06b1))
* add Google Chat webhook client with retry classification ([4e3e569](https://github.com/michaelmao798006/sentry-google-chat/commit/4e3e5692551f7ef9d4d614bc40bd5eb5010de3ec))
* add per-space delivery queue with throttling and retries ([0074b53](https://github.com/michaelmao798006/sentry-google-chat/commit/0074b5368c6821829781986aeec6fd5e8e83caf2))
* add Zod schemas for event_alert and metric_alert webhooks ([2ef71ce](https://github.com/michaelmao798006/sentry-google-chat/commit/2ef71ce5d10327e84f11e024d4f334dd56d34646))
* normalize Sentry payloads into AlertEvent domain model ([9301a33](https://github.com/michaelmao798006/sentry-google-chat/commit/9301a33eadf40e74e40577cf3e5759be558848cb))
* render AlertEvent as Google Chat cardsV2 message ([b7ea1e2](https://github.com/michaelmao798006/sentry-google-chat/commit/b7ea1e26cd42bade823dee4f01421d3acbc73cce))
* route alerts to Google Chat spaces by project slug ([3c92545](https://github.com/michaelmao798006/sentry-google-chat/commit/3c925456bc437625caeaf2e19042ab49f26a4942))
* verify Sentry webhook HMAC-SHA256 signature ([b331bed](https://github.com/michaelmao798006/sentry-google-chat/commit/b331bed276d57365b3c1cdb304b417540052b4aa))
* wire Hono webhook endpoint with verify, route, enqueue ([c27d68c](https://github.com/michaelmao798006/sentry-google-chat/commit/c27d68c2dcbf28c9c1a830d4fd12482e26157b4f))


### Bug Fixes

* **deps:** update dependency @hono/node-server to v2.1.0 ([#3](https://github.com/michaelmao798006/sentry-google-chat/issues/3)) ([0d7b258](https://github.com/michaelmao798006/sentry-google-chat/commit/0d7b258ed8a9e4a4d28d5733bf7b04b029baf94e))
* **deps:** update dependency @hono/node-server to v2.1.5 ([#43](https://github.com/michaelmao798006/sentry-google-chat/issues/43)) ([f5a2473](https://github.com/michaelmao798006/sentry-google-chat/commit/f5a247314f67131c9dcd6f64a5e933d22e1f9d5c))
* **deps:** update dependency @hono/node-server to v2.1.6 ([#61](https://github.com/michaelmao798006/sentry-google-chat/issues/61)) ([7623eae](https://github.com/michaelmao798006/sentry-google-chat/commit/7623eaec776d8a11290d3840ff5d306330223d1c))
* **deps:** update dependency @hono/node-server to v2.1.8 ([#64](https://github.com/michaelmao798006/sentry-google-chat/issues/64)) ([a81f59d](https://github.com/michaelmao798006/sentry-google-chat/commit/a81f59d5dc2df6defe7121eb311a6e36faeb84d6))
* **deps:** update dependency @sentry/node to v10.69.0 ([#11](https://github.com/michaelmao798006/sentry-google-chat/issues/11)) ([753ac15](https://github.com/michaelmao798006/sentry-google-chat/commit/753ac157689ffa17c31e8f22de2a4470d7e57ea8))
* **deps:** update dependency @sentry/node to v10.70.0 ([#17](https://github.com/michaelmao798006/sentry-google-chat/issues/17)) ([5819f1c](https://github.com/michaelmao798006/sentry-google-chat/commit/5819f1c2f5a5432c666997baacaafbd6250a802c))
* **deps:** update dependency @sentry/node to v10.73.0 ([#22](https://github.com/michaelmao798006/sentry-google-chat/issues/22)) ([ac6e301](https://github.com/michaelmao798006/sentry-google-chat/commit/ac6e3010a70655322719e4aaf33d37fcdc91ae36))
* **deps:** update dependency @sentry/node to v10.74.0 ([#32](https://github.com/michaelmao798006/sentry-google-chat/issues/32)) ([ffcdfab](https://github.com/michaelmao798006/sentry-google-chat/commit/ffcdfabb7a313fefb340a866b2f9bc29b4df097a))
* **deps:** update dependency @sentry/node to v10.75.0 ([#36](https://github.com/michaelmao798006/sentry-google-chat/issues/36)) ([20d9c34](https://github.com/michaelmao798006/sentry-google-chat/commit/20d9c34370548170d953ada60fe689fbe1e67e17))
* **deps:** update dependency @sentry/node to v10.75.3 ([#39](https://github.com/michaelmao798006/sentry-google-chat/issues/39)) ([f076749](https://github.com/michaelmao798006/sentry-google-chat/commit/f0767491b8f821f48ef4180291561ad95f976a60))
* **deps:** update dependency @sentry/node to v10.76.2 ([#46](https://github.com/michaelmao798006/sentry-google-chat/issues/46)) ([64deefa](https://github.com/michaelmao798006/sentry-google-chat/commit/64deefaa1b969ac3a33a9d32143c588636effd0a))
* **deps:** update dependency @sentry/node to v10.78.0 ([#58](https://github.com/michaelmao798006/sentry-google-chat/issues/58)) ([abf5c9f](https://github.com/michaelmao798006/sentry-google-chat/commit/abf5c9f06a73b75018db7092aef283513438c240))
* **deps:** update dependency hono to v4.12.30 ([#7](https://github.com/michaelmao798006/sentry-google-chat/issues/7)) ([f97c1ae](https://github.com/michaelmao798006/sentry-google-chat/commit/f97c1ae4e44be1b78ffb171e832c937319695461))
* **deps:** update dependency hono to v4.13.1 ([#12](https://github.com/michaelmao798006/sentry-google-chat/issues/12)) ([bb91284](https://github.com/michaelmao798006/sentry-google-chat/commit/bb91284ca1358041c70e9b3de0c19c77fd5a7907))
* **deps:** update dependency hono to v4.13.13 ([#41](https://github.com/michaelmao798006/sentry-google-chat/issues/41)) ([223976c](https://github.com/michaelmao798006/sentry-google-chat/commit/223976cb28b63959232d9041083d597ad2ae3cce))
* **deps:** update dependency hono to v4.13.16 ([#56](https://github.com/michaelmao798006/sentry-google-chat/issues/56)) ([c187ee6](https://github.com/michaelmao798006/sentry-google-chat/commit/c187ee67dad3b48d97bb3f2662bb8f7f65726514))
* **deps:** update dependency hono to v4.13.18 ([#62](https://github.com/michaelmao798006/sentry-google-chat/issues/62)) ([87975d8](https://github.com/michaelmao798006/sentry-google-chat/commit/87975d8c2ccb0682ee0c992c65921f1daa3f7244))
* **deps:** update dependency hono to v4.13.19 ([#67](https://github.com/michaelmao798006/sentry-google-chat/issues/67)) ([1d38f59](https://github.com/michaelmao798006/sentry-google-chat/commit/1d38f596cf1ca494b9456ee665d95d835184d318))
* **deps:** update dependency hono to v4.13.3 ([#20](https://github.com/michaelmao798006/sentry-google-chat/issues/20)) ([c0f7578](https://github.com/michaelmao798006/sentry-google-chat/commit/c0f7578359f2687b4e0e89b59aaa5c14969f9655))
* **deps:** update dependency hono to v4.13.5 ([#21](https://github.com/michaelmao798006/sentry-google-chat/issues/21)) ([bf51ba3](https://github.com/michaelmao798006/sentry-google-chat/commit/bf51ba3cc26a935472412258b0766dd78d6992d5))
* **deps:** update dependency hono to v4.13.7 ([#29](https://github.com/michaelmao798006/sentry-google-chat/issues/29)) ([477f883](https://github.com/michaelmao798006/sentry-google-chat/commit/477f883c8dfd41c4b301db8b977f7504d7d642c6))
* **deps:** update dependency hono to v4.13.8 ([#34](https://github.com/michaelmao798006/sentry-google-chat/issues/34)) ([b67e463](https://github.com/michaelmao798006/sentry-google-chat/commit/b67e4632e966699235d1c4c71ee129b2bfaa68a5))
* **deps:** update dependency pino to v10.4.0 ([#48](https://github.com/michaelmao798006/sentry-google-chat/issues/48)) ([88b60fd](https://github.com/michaelmao798006/sentry-google-chat/commit/88b60fd00ce7c4cf29658a351bb0d4c910b7bfdd))
* **deps:** update dependency zod to v4.5.4 ([#24](https://github.com/michaelmao798006/sentry-google-chat/issues/24)) ([167cc78](https://github.com/michaelmao798006/sentry-google-chat/commit/167cc781c4c462562e43f879eb2ed54585478dbb))
* **deps:** update dependency zod to v4.6.5 ([#33](https://github.com/michaelmao798006/sentry-google-chat/issues/33)) ([c4878e7](https://github.com/michaelmao798006/sentry-google-chat/commit/c4878e7f9e76e90b87bfa3d41b6807cd288dae7f))
* **deps:** update dependency zod to v4.6.7 ([#51](https://github.com/michaelmao798006/sentry-google-chat/issues/51)) ([bc8e40a](https://github.com/michaelmao798006/sentry-google-chat/commit/bc8e40a517b906a7f5dab75676597cae5579cf79))

## 1.0.0 (2026-05-29)


### Features

* add entrypoint, pino logger, and Sentry self-instrumentation ([a720aeb](https://github.com/raisedadead/sentry-google-chat/commit/a720aeb5493d2938792f45f181d92111502007e8))
* add env config loader with Zod validation ([2b846a4](https://github.com/raisedadead/sentry-google-chat/commit/2b846a4b4341384c12281358366d88b21850b751))
* add Google Chat webhook client with retry classification ([d0d3f80](https://github.com/raisedadead/sentry-google-chat/commit/d0d3f8017c8c5db24900d7b92e4cfa6a5e3028c7))
* add per-space delivery queue with throttling and retries ([3e4c5a0](https://github.com/raisedadead/sentry-google-chat/commit/3e4c5a021591cd6acc65391ec3ba232bc97a9f85))
* add Zod schemas for event_alert and metric_alert webhooks ([2a308fd](https://github.com/raisedadead/sentry-google-chat/commit/2a308fdcaba63528c733b43f0f9fe576e0561f99))
* normalize Sentry payloads into AlertEvent domain model ([d13d5f0](https://github.com/raisedadead/sentry-google-chat/commit/d13d5f0db3e28a7c96196368b3d010959211e86c))
* render AlertEvent as Google Chat cardsV2 message ([bfe1c16](https://github.com/raisedadead/sentry-google-chat/commit/bfe1c161439e6701bf8f1e3f721fdc6c2a6b2132))
* route alerts to Google Chat spaces by project slug ([46f0072](https://github.com/raisedadead/sentry-google-chat/commit/46f00728fe62fc5f710d69bb133e31600a662cd6))
* verify Sentry webhook HMAC-SHA256 signature ([83a736f](https://github.com/raisedadead/sentry-google-chat/commit/83a736f35d5be126765d794dd970bc9e720426c1))
* wire Hono webhook endpoint with verify, route, enqueue ([45d9510](https://github.com/raisedadead/sentry-google-chat/commit/45d951008daa6c17ace9189968de0804676f0b4f))

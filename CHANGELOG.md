# Changelog

## [0.11.0](https://github.com/OKDP/okdp-control-plane-server/compare/v0.10.0...v0.11.0) (2026-12-11)


### Features

* **auth:** impersonate the caller on every Kubernetes call ([f4350fb](https://github.com/OKDP/okdp-control-plane-server/commit/f4350fb904e2d9a6db5ad04ff3a4bdd94cc55d27))
* **chart:** add GitOps mode config, hardened pod, and Flux sync RBAC ([ef2cd74](https://github.com/OKDP/okdp-control-plane-server/commit/ef2cd74d0c61133edf666cdfc186e11b0fa813b6))
* **gitops:** add Context split and Git-backed KuboCD persistence ([a7e4ace](https://github.com/OKDP/okdp-control-plane-server/commit/a7e4ace05c62ede757eff31ea0f0b139226f4c6c))
* **gitops:** add Git desired-state store and Flux sync adapter ([c766499](https://github.com/OKDP/okdp-control-plane-server/commit/c76649983887f86c16136ba97dc3a6713e67bd5e))
* **members:** manage project members from the API ([0ba688f](https://github.com/OKDP/okdp-control-plane-server/commit/0ba688ff45cafb79a39bbf624a6b232dce393740))


### Bug Fixes

* keep a service Installing until its pods are ready ([7385bda](https://github.com/OKDP/okdp-control-plane-server/commit/7385bdae38492574ad1d97a11ee4348dce89147e))
* resolve Open URL for custom instance names ([bdbf0a5](https://github.com/OKDP/okdp-control-plane-server/commit/bdbf0a59595e31188704f51de67c982caa06244c))
* **secret-stores:** report the actual provider of each store ([dd63157](https://github.com/OKDP/okdp-control-plane-server/commit/dd63157737d5ab71815bb00e3cf34387e55a50fd))


### Documentation

* **gitops:** update OpenAPI spec, README, and architecture notes ([9ebb76a](https://github.com/OKDP/okdp-control-plane-server/commit/9ebb76ac77f2f59235724b5b3b8f01f1f009a9c4))

## [0.10.0](https://github.com/OKDP/okdp-control-plane-server/compare/v0.9.0...v0.10.0) (2026-10-09)


### Features

* support private registries for package tags and schemas ([dfe56e0](https://github.com/OKDP/okdp-control-plane-server/commit/dfe56e02b30af7326c6f70c011babdf2b8ba4a95))

## [0.9.0](https://github.com/OKDP/okdp-control-plane-server/compare/v0.8.0...v0.9.0) (2026-09-25)


### Features

* **auth:** log the authenticated caller on every request ([390cf2c](https://github.com/OKDP/okdp-control-plane-server/commit/390cf2c1097e9ad0b0f9d1413e95835c9ae05092))
* **auth:** make the token's audience check mandatory ([96c84d1](https://github.com/OKDP/okdp-control-plane-server/commit/96c84d13d66201564c3c2a9971c7337edd894740))
* **auth:** verify the bearer token on every API call ([a1d7774](https://github.com/OKDP/okdp-control-plane-server/commit/a1d77741f3bb6775a184ed8920d8928c4cae8d39))
* **auth:** verify the token names the console, and cover every route ([11723c5](https://github.com/OKDP/okdp-control-plane-server/commit/11723c597219690b5e2735dd399c689c62c4a24b))


### Bug Fixes

* resolve pod/status selection via the Release's owned HelmReleases ([672a10a](https://github.com/OKDP/okdp-control-plane-server/commit/672a10a5015292005d0d04c0a0b374f485c17944))
* scope the Open-URL Ingress lookup to the instance's own Release ([cb2552c](https://github.com/OKDP/okdp-control-plane-server/commit/cb2552ccc418368fac04044d0d304fa3e9d72acf))

## [0.8.0](https://github.com/OKDP/okdp-control-plane-server/compare/v0.7.1...v0.8.0) (2026-08-28)


### Features

* **secret-stores:** let kubernetes auth pick its ServiceAccount ([#76](https://github.com/OKDP/okdp-control-plane-server/issues/76)) ([061c64f](https://github.com/OKDP/okdp-control-plane-server/commit/061c64f2dd0bc7351b753174f0b2658fd1c9b664))


### Bug Fixes

* **docs:** align the README versions with the released 0.7.1 ([d3e9fda](https://github.com/OKDP/okdp-control-plane-server/commit/d3e9fda2309bdf9f700461da908d0ce15d6869f9))
* **external-secrets:** answer 400 on a rejected import, not 500 ([9c2fec1](https://github.com/OKDP/okdp-control-plane-server/commit/9c2fec144c4276581156ce9531a4a6f938a15c31))
* **external-secrets:** refuse a negative refresh interval, and write the tests in English ([9014410](https://github.com/OKDP/okdp-control-plane-server/commit/9014410a030a6eb8eca3bf68e8e1355cfcc6a39b))
* **secret-stores:** clone the CA bundle in DeepCopy ([3a50e9f](https://github.com/OKDP/okdp-control-plane-server/commit/3a50e9f3bbf93c6c43a4cbfe22ed5809e93bc658))
* **secret-stores:** look the Vault token up with GET, not POST ([a2448f7](https://github.com/OKDP/okdp-control-plane-server/commit/a2448f7821abbcb544eb15706553e924f7af91a6)), closes [#73](https://github.com/OKDP/okdp-control-plane-server/issues/73)
* **secret-stores:** send the Vault CA bundle as base64, as the CRD requires ([ccca43d](https://github.com/OKDP/okdp-control-plane-server/commit/ccca43d840d0932a40d69c8ad5665fb3b09f9cc4))
* **sse:** capture the request context before the scanner goroutine ([1c6c8eb](https://github.com/OKDP/okdp-control-plane-server/commit/1c6c8eb72df3057f56c6eaa468599a17e00854af))
* **sse:** keep idle streams alive through proxies ([e2db7f3](https://github.com/OKDP/okdp-control-plane-server/commit/e2db7f3c0219ca20794102ecc6f6ca009db13579))
* **sse:** keep the log-follow streams alive too ([04c1900](https://github.com/OKDP/okdp-control-plane-server/commit/04c19003c8e0cb76d4dae1cfb69c5443bfce885c))

## [0.7.1](https://github.com/OKDP/okdp-control-plane-server/compare/v0.7.0...v0.7.1) (2026-08-23)


### Bug Fixes

* **catalog:** nest the services under their console section in the Context ([41ddf2e](https://github.com/OKDP/okdp-control-plane-server/commit/41ddf2eb8b665af5399959645b54c921259b69d4))

## [0.7.0](https://github.com/OKDP/okdp-control-plane-server/compare/v0.6.0...v0.7.0) (2026-08-21)


### ⚠ BREAKING CHANGES

* **context:** read the platform configuration from a single platform Context
* rename the Go module and chart to okdp-control-plane-server

### Features

* add a Helm chart for the server ([#19](https://github.com/OKDP/okdp-control-plane-server/issues/19)) ([3a7b63e](https://github.com/OKDP/okdp-control-plane-server/commit/3a7b63e18f42f3f73269c72302f7bd7a8d800686))
* add menu metadata to the catalog API ([b2871e5](https://github.com/OKDP/okdp-control-plane-server/commit/b2871e535fb567e0a46a137f2a7dfbbe4b7704b3)), closes [#35](https://github.com/OKDP/okdp-control-plane-server/issues/35)
* build and publish the server image (Dockerfile + CI) ([f86a49d](https://github.com/OKDP/okdp-control-plane-server/commit/f86a49dd2c5c244e89a27473b5c3f8ef3ee29ce0))
* **capabilities:** publish the console OIDC client from the Context ([0588d75](https://github.com/OKDP/okdp-control-plane-server/commit/0588d755e45850795d09312633d556953d064ed8))
* **chart:** render the proxy variables ([19ccbb4](https://github.com/OKDP/okdp-control-plane-server/commit/19ccbb4dc1a53afe7b75ff22a8c3997d60f0f337))
* **connections:** manage external project connections ([743cdb3](https://github.com/OKDP/okdp-control-plane-server/commit/743cdb354ad0e133ff396a7be2e7b7bd98b9e91b))
* **context:** read the platform configuration from a single platform Context ([9e9ecfd](https://github.com/OKDP/okdp-control-plane-server/commit/9e9ecfd38b956e7c41dadf50af24cac988a4030e))
* **identity:** answer a structured 501 when the platform does not provision OIDC clients ([e57ba38](https://github.com/OKDP/okdp-control-plane-server/commit/e57ba38a2937fe32eba004be3e92a2103fca492f))
* **identity:** gate the identity API and add a capabilities endpoint ([b8040ef](https://github.com/OKDP/okdp-control-plane-server/commit/b8040efec652d5e1b2701115021a9f91857edb60))
* **identity:** gate the identity API and publish a capabilities endpoint ([b79b72f](https://github.com/OKDP/okdp-control-plane-server/commit/b79b72fb23069b2ed9363cbade376627735776f8))
* kubocd context cloning per project ([17222ba](https://github.com/OKDP/okdp-control-plane-server/commit/17222bac3cc3842171649ca61330234247e40f43))
* manage the service catalog from the Control Plane ([#13](https://github.com/OKDP/okdp-control-plane-server/issues/13)) ([db7a914](https://github.com/OKDP/okdp-control-plane-server/commit/db7a914fed861ab4b7ec31406ef6e01aba32db67))
* only expose a service URL when an Ingress routes to it ([06eb656](https://github.com/OKDP/okdp-control-plane-server/commit/06eb656b33f106762701bcc81c1250ea121ccd2b))
* per service package repository override ([#22](https://github.com/OKDP/okdp-control-plane-server/issues/22)) ([11c87ad](https://github.com/OKDP/okdp-control-plane-server/commit/11c87ad50b2ab6d41e1442e5ff2a882c0d3c147f))
* project handler backed by k8s namespaces ([f61b9fa](https://github.com/OKDP/okdp-control-plane-server/commit/f61b9fac6ed8dc67ec053f348f751fd359d4b1c5))
* **schema:** support quoted values in title options ([459023d](https://github.com/OKDP/okdp-control-plane-server/commit/459023d174b5146928ac60e9bab5aae1029b9c7f))
* secrets and keycloak integration ([8696aad](https://github.com/OKDP/okdp-control-plane-server/commit/8696aadc4b4dbe3efadcfa982c6e951747dae77a))
* **service:** fall back to the &lt;service&gt;[-console]-&lt;namespace&gt; host convention ([1bdb5d1](https://github.com/OKDP/okdp-control-plane-server/commit/1bdb5d1fde5e88df79f6f9379f7de821962eb1a8))
* **service:** resolve instance URL from role-aware host conventions ([931d84a](https://github.com/OKDP/okdp-control-plane-server/commit/931d84a6296d288a171778f851c272aaf9aae81e))
* spark applications endpoints ([5b603a7](https://github.com/OKDP/okdp-control-plane-server/commit/5b603a7e0939133f3502e5b77a6f14235cde96dc))
* spark history server endpoints ([98019df](https://github.com/OKDP/okdp-control-plane-server/commit/98019df81ef50b7b3c534d8e19f4172f6290a63b))
* support updating a project description (PUT /api/projects/:name) ([e87de5e](https://github.com/OKDP/okdp-control-plane-server/commit/e87de5e5490e76891b894d76e143ba4b2c59f845))
* typed project connections on the KuboCD Connection/Contract model ([eba4da2](https://github.com/OKDP/okdp-control-plane-server/commit/eba4da2557ff3b02e7082f559e504eac6b2a1f78))


### Bug Fixes

* **api:** let concurrent callers wait for the CRD probe ([08572ca](https://github.com/OKDP/okdp-control-plane-server/commit/08572ca9ae771d9ee4a2a3406d48b19a02726b59))
* **api:** resolve and validate the project on every project route ([d634b49](https://github.com/OKDP/okdp-control-plane-server/commit/d634b49515cd0da3b0276468afd8692ad2ab7994))
* **catalog:** report a package repository with no path instead of panicking ([b656037](https://github.com/OKDP/okdp-control-plane-server/commit/b6560379f240f5a9ba3d3973ca89375981251987))
* **catalog:** support registries requiring the anonymous token flow like ghcr.io ([34782cf](https://github.com/OKDP/okdp-control-plane-server/commit/34782cf6bdbf137780a54971e552796352b62f41))
* **chart:** default the allowed origin to an example host ([e719d60](https://github.com/OKDP/okdp-control-plane-server/commit/e719d60ed2627e8fa256dee7dce19b4a1e3714cc))
* **chart:** point the default image and the docs at the renamed repository ([2a6e621](https://github.com/OKDP/okdp-control-plane-server/commit/2a6e62163ceb9af3ace850f70921b9dd50f92722))
* **connections:** drop the replaced Secret only after the update lands ([ec8c114](https://github.com/OKDP/okdp-control-plane-server/commit/ec8c1144236e28306583dd3843189346020e2387))
* **connections:** keep the secret when the name was taken concurrently ([191de66](https://github.com/OKDP/okdp-control-plane-server/commit/191de66298f2fe04d99d5def15fe492280085b47))
* **connections:** refuse a secret another connection owns ([ee6fc99](https://github.com/OKDP/okdp-control-plane-server/commit/ee6fc99611e6a38cbb0a62e76daba4de929670ed))
* **connections:** refuse to adopt a credentials Secret we do not own ([aac28ce](https://github.com/OKDP/okdp-control-plane-server/commit/aac28ce92466b8f8dedd4b9bb44898eb48531f6b))
* grant the server update/patch on namespaces for project edits ([90a34f7](https://github.com/OKDP/okdp-control-plane-server/commit/90a34f70ccc1ba26f287171602977f129cccee66))
* **identity:** advertise user management only when its CRDs are served ([796662a](https://github.com/OKDP/okdp-control-plane-server/commit/796662a7b1c2b1365b16c928c00067eaa4d439e0))
* **identity:** keep the egress proxy when Keycloak TLS verification is off ([5c67cff](https://github.com/OKDP/okdp-control-plane-server/commit/5c67cff0d508f3a593d7fbb34b6fff809dcf72ce))
* **identity:** require every kubauth CRD before serving the identity API ([0ba1fe1](https://github.com/OKDP/okdp-control-plane-server/commit/0ba1fe1507c0d473be976ab8d02588b18a387cb7))
* **identity:** resolve the OIDC client provisioning from one field ([ccd9992](https://github.com/OKDP/okdp-control-plane-server/commit/ccd9992dc79c09b6426d269e4a412bcebd4313bb))
* **identity:** validate every provisioning provider at startup ([d99b35b](https://github.com/OKDP/okdp-control-plane-server/commit/d99b35b44bb425710a340e8956c8cf26fad8cf8a))
* **logs:** stream long log lines and report scanner failures ([f299903](https://github.com/OKDP/okdp-control-plane-server/commit/f299903ce35b6476ddfe8261e3730a7d45f7d1e1))
* **rbac:** grant the resources the server actually reads ([6c35df2](https://github.com/OKDP/okdp-control-plane-server/commit/6c35df2f4c6ac4cc450f12faa3178e1aa5d7ab2a))
* **secrets:** guard each external-secrets group on the CRD it uses ([942a154](https://github.com/OKDP/okdp-control-plane-server/commit/942a1547bd151b69f9b4e7baef15c24708659511))
* **server:** bound outgoing calls and incoming connections with timeouts ([ee56295](https://github.com/OKDP/okdp-control-plane-server/commit/ee562950c1f7adc7d46857315ef1ebac1a1b2791))
* **services:** expose the Spark UIs through the web proxy host ([34b6600](https://github.com/OKDP/okdp-control-plane-server/commit/34b66004bd61108221be890860c7f8573d46d8ea))
* **services:** resolve SSE service URLs through the ingress ([831b383](https://github.com/OKDP/okdp-control-plane-server/commit/831b38328c2fd2d568fab2fa062cec6be6a77446))
* **services:** scope service deletion to the exact release ([8357454](https://github.com/OKDP/okdp-control-plane-server/commit/8357454b96e9d7c185eb1a626af3da677384b188))


### Performance Improvements

* **api:** probe the CRDs outside the availability lock ([d1b7bc7](https://github.com/OKDP/okdp-control-plane-server/commit/d1b7bc78fc3a7cffc5e3eadb54f6922231f0f108))
* **catalog:** cache registry tag listings for five minutes ([8b52033](https://github.com/OKDP/okdp-control-plane-server/commit/8b52033e8e7fa2643e7a9771e91004fda2f63569))
* **catalog:** fall back to the default version when a tag listing fails ([9e2a3d0](https://github.com/OKDP/okdp-control-plane-server/commit/9e2a3d0e5b6f078ade0ee8a8ea7621ea2978cda3))
* **catalog:** resolve the package repository once and list OCI tags in parallel ([02959d1](https://github.com/OKDP/okdp-control-plane-server/commit/02959d17a4f0d7a1abc687dd5547793fa5a7c7e0))
* **context:** cache the platform Context for a short TTL ([0f82abc](https://github.com/OKDP/okdp-control-plane-server/commit/0f82abcec95c6a905a6be9327d9e7f415792f892))
* **context:** invalidate the cache after every catalog write ([ddb9f1e](https://github.com/OKDP/okdp-control-plane-server/commit/ddb9f1e8162d5be6d14ae343e47b904d476c95fb))
* **k8s:** raise the client rate limit above the client-go defaults ([6ccd30e](https://github.com/OKDP/okdp-control-plane-server/commit/6ccd30ec3b7f0659227e664b15987da9e3c954f6))
* **metrics:** add a per-project metrics endpoint ([a26efa4](https://github.com/OKDP/okdp-control-plane-server/commit/a26efa4c68c6ced3dcc59050bcdade1f2067c1e0))
* **metrics:** aggregate project metrics from two namespace lists ([90318bc](https://github.com/OKDP/okdp-control-plane-server/commit/90318bc4ffe836e8128adcd8425f8bb5df6a60cb))
* **metrics:** correct the stale per-pod comment ([99576ea](https://github.com/OKDP/okdp-control-plane-server/commit/99576eadd8a115a972c1002e8889ae373e6f53d7))
* **metrics:** give the project metrics route its own swagger block ([53dfa88](https://github.com/OKDP/okdp-control-plane-server/commit/53dfa884251a8d0509718065e5b729288d291774))
* **metrics:** list pod metrics once per namespace instead of per pod ([4fa7efb](https://github.com/OKDP/okdp-control-plane-server/commit/4fa7efbf00a71eb8503b8758e798fd33fca92364))
* **schema:** collapse concurrent cache misses with singleflight ([57b6b34](https://github.com/OKDP/okdp-control-plane-server/commit/57b6b3416b460fb778ad5f1cab28a527dc5e554c))
* **services:** list pods once per namespace instead of once per instance ([4ef3cbf](https://github.com/OKDP/okdp-control-plane-server/commit/4ef3cbf4de2482f24faf17161b8ee7faf251b684))


### Code Refactoring

* rename the Go module and chart to okdp-control-plane-server ([6849239](https://github.com/OKDP/okdp-control-plane-server/commit/6849239f28154edadcf83ed33d559780835c3821))

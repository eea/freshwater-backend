# Changelog


## [6.1.7-9](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-9) - 2026-12-30T01:14:56Z

### Dependency updates

##### [eea.genai.blocks](https://github.com/eea/eea.genai.blocks/releases): 1.0 ~ 1.1

* Feature: contribute a block AI toggle to the shared GenAI controlpanel and
  expose the generation-capable block types from the registered block
  knowledge, so the editor offers AI only where the backend supports it.
* Change: refuse ``@llm-generate-blocks`` and ``@llm-rewrite-blocks`` with 403
  when the GenAI master switch or the block toggle is off, instead of failing
  with 500 inside the agent.
* Change: block AI is enabled by default once the add-on is installed, which is
  the act that opts in; the toggle defaults to off while the profile records
  are missing, and the global GenAI switch still gates every call.
* Add: uninstall profile removing the block AI registry record.

##### [eea.genai.core](https://github.com/eea/eea.genai.core/releases): 1.3 ~ 1.4

* Change: Skip GenAI settings sections whose registry records are missing
  [razvanMiu]

##### [eea.genai.summary](https://github.com/eea/eea.genai.summary/releases): 2.1 ~ 2.2

* Change: refuse ``@llm-summary`` and ``@llm-summary-batch`` with 403 when the
  GenAI master switch is off, instead of failing with 500 inside the agent.
* Fix: ``@llm-summary`` honours the per-content ``allow_llm_summary`` opt-out;
  it was only applied by the batch endpoint.


## [6.1.7-8](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-8) - 2026-12-25T01:16:57Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-5 ~ 6.1.7-6 

##### eeacms/plone-backend:[6.1.7-6](https://github.com/eea/plone-backend/releases/tag/6.1.7-6)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.7 ~ 1.8


## [6.1.7-7](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-7) - 2026-12-23T19:28:59Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-4 ~ 6.1.7-5 

##### eeacms/plone-backend:[6.1.7-5](https://github.com/eea/plone-backend/releases/tag/6.1.7-5)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.4 ~ 1.5

* Fix: Replace ``pkg_resources`` with ``importlib.metadata`` in ``@system``
 endpoint for Python 3.13 / setuptools compatibility.
 [avoinea]
* Change: Bump ``betterleaks-action`` to ``v0.3.0``.
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.5 ~ 9.0

* Breaking: Remove legacy captcha browser views and REST API endpoints and add
 upgrade step to clean up legacy captcha registry records.
 [jladage, avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.3 ~ 14.4

* Bug fix: working copies of folderish content get a complete "Initial
 version". Reverting a working copy to it no longer empties it and no longer
 makes Apply fail with "Unauthorized" - refs #311249
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 14.0 ~ 15.0

* Breaking: Move Flourish visualization browser views and FTI to ``eea.website.policy``.
  [jladage, avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.3 ~ 14.4

* Bug fix: working copies of folderish content get a complete "Initial
  version". Reverting a working copy to it no longer empties it and no longer
  makes Apply fail with "Unauthorized" - refs #311249
  [dobri1408]


## [6.1.7-6](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-6) - 2026-12-23T02:13:09Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-3 ~ 6.1.7-4 

##### eeacms/plone-backend:[6.1.7-4](https://github.com/eea/plone-backend/releases/tag/6.1.7-4)
###### Internal

- ci(betterleaks): use the shared EEA action and add a weekly history audit - [valentinab25 - [`a936721`](https://github.com/eea/plone-backend/commit/a9367219cf93758c8e87a1cc483427b1724c104f)]

### Internal

- ci(betterleaks): use the shared EEA action and add a weekly history audit - [valentinab25 -  [`df0c2b0`](https://github.com/eea/freshwater-backend/commit/df0c2b0b387438f8865b8cb79ea028474744b638)]

## [6.1.7-5](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-5) - 2026-12-22T19:09:39Z

### Internal

- chore: build and push amd64+arm64 images from Jenkins on one agent

One docker agent for the whole job, no Rancher 1 upgrade stage, and the
devel image (when DEVEL_IMAGE is set) pushed multi-arch as :latest.

The GitHub Actions arm64 image workflow is removed: Jenkins builds both architectures. - [valentinab25 -  [`6f9c7b1`](https://github.com/eea/freshwater-backend/commit/6f9c7b129ef86ec256323958f865426e47534d41)]

## [6.1.7-4](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-4) - 2026-12-18T00:47:50Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 13.0 ~ 14.0

* Fix: Move the ``eea-dataconnector-virtual-ids`` ZCML feature into
  ``meta.zcml`` (included from ``configure.zcml``), reject non-dict/empty/
  multi-statement parsed SQL with ``ValueError`` across connector execution
  and distinct refresh, use unqualified column names on outer ``UNION``
  ``WHERE`` filters, and warn on undeclared stored filters during distinct
  refresh - refs #310349
  [eea]
* Fix: Match numeric cells against string candidates via canonical number text
  in ``queryfilter`` (and format integral floats as integers in
  ``distinct_column_values``), return empty results on CSV virtual pages when
  the pinned ID column is absent, wrap ``GROUP BY``/``HAVING`` and guard empty
  SQL in ``_build_distinct_sql``, apply stored non-ID filters during distinct
  value queries, log dropped pinned-ID overrides, omit upstream endpoint URLs
  from public ``BadGateway``/``GatewayTimeout`` messages, and declare the
  ``eea-dataconnector-virtual-ids`` ZCML feature - refs #310349
  [eea]
* Feature: Merge stored ``data_query`` presets with request filters on virtual
  containers and virtual pages (contexts with ``virtual_id_parameter``):
  ``@connector-data`` endpoints drop the container's ID default while keeping
  other stored presets, request filters add or replace by index except the
  pinned virtual ID on virtual pages, and page expansions keep all stored
  filters including the ID default. Note for IED: this changes stored-filter
  handling on the ``facility`` virtual container while leaving non-virtual
  connector pages unchanged - refs #310349
  [eea]
* Fix: Omit the empty ``data`` placeholder from unexpanded ``connector-data``
  component responses (return ``@id``, ``path``, and ``payload`` only) so
  ``volto-datablocks`` does not cache an empty result and suppress its own
  fetch - refs #310349
  [eea]
* Fix: Pin the virtual page's own ``virtual_id_parameter`` row in canonical
  ``data_query`` (dropping request filters for that index) for both Discodata
  and CSV/file providers so callers can add filters without replacing or
  removing the virtual ID - refs #310349
  [eea]
* Feature: Add public ``distinct_column_values`` helper in
  ``eea.api.dataconnector.adapter`` to fetch paged distinct column values from
  a connector's SQL reusing Discodata timeouts and circuit breakers -
  refs #310349
  [eea]
* Feature: Treat a virtual container's ``virtual_id_parameter`` as an
  implicitly declared parameter for SQL filtering and the ``@connector-data``
  cache key (with explicit ``table*param`` declarations winning), and require
  it on virtual pages while keeping it optional on the container itself -
  refs #310349
  [eea]
* Fix: Allow-list ``@connector-data`` request parameters per provider type
  (declared ``parameters``, ``p``, ``nrOfHits``, and conditional
  ``db_version`` for Discodata; CSV header columns, ``p``, and ``nrOfHits``
  for File/CSV) for execution, cache key, and echoed ``payload``, normalize
  the cache key independently of the echoed payload, and log a one-time
  warning per provider path and parameter name when a dropped Discodata name
  matches a result column - refs #310348
  [razvanMiu]
* Change: Discodata providers with no declared ``parameters`` no longer
  filter by URL or request-body names - refs #310348
  [razvanMiu]
* Change: An undeclared request name that matches a result column no longer
  filters rows - refs #310348
  [razvanMiu]
* Fix: Typed ``name:float`` filters now apply, and parameter names containing
  ``float`` are no longer mangled - refs #310348
  [razvanMiu]
* Fix: File/CSV providers now paginate from URL ``p`` and ``nrOfHits``
  parameters - refs #310348
  [razvanMiu]
* Change: The echoed ``payload`` omits names that are not allowed, except
  ``db_version`` which is always echoed (the client's valid value or
  ``latest``), as before this release. Until ``eea/volto-datablocks#167``
  ships, SSR preload misses (one extra POST per datablock, same backend cache
  entry, no extra Discodata load) for visitors whose URL carries an unallowed
  name and for blocks whose config form carries an undeclared name - refs
  #310348
  [razvanMiu]
* Change: ``extra_conditions`` is no longer accepted from requests (no
  released frontend sent it) - refs #310348
  [razvanMiu]
* Change: The connector's stored ``data_query`` (editor-saved filter) now also
  applies on the classic ``@@provided_data`` table and the
  ``@@download-provider-data`` xlsx export, so they match what the charts
  show - refs #310348
  [razvanMiu]
* Fix: ``db_version`` is accepted only as a single identifier token (letters,
  digits, underscore); non-string, repeated, and other invalid values no
  longer answer 500 and fall back to ``latest`` - refs #310348
  [razvanMiu]
* Fix: Discodata requests use a 5.0s connect and 30.0s read timeout, tuned by
  ``DISCODATA_CONNECT_TIMEOUT``, ``DISCODATA_READ_TIMEOUT`` and
  ``DISCODATA_TIMEOUT``; failures answer 502 and timeouts answer 504 instead
  of returning empty data - refs #310184
  [razvanMiu]
* Fix: A SQL error answered with ``{"errors": ...}`` is logged as a warning and
  cached as empty results - refs #310184
  [razvanMiu]
* Change: provider ``results`` is always an object keyed by column and ``{}``
  when empty - refs #310184
  [razvanMiu]
* Fix: Discodata transport failures and HTTP 5xx answers open a per-endpoint or
  per-statement circuit breaker for 15.0 seconds, tuned by
  ``DISCODATA_CIRCUIT_COOLDOWN`` (``0`` disables them), so one slow statement
  cannot exhaust every connector - refs #310184
  [razvanMiu]


## [6.1.7-3](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-3) - 2026-12-17T01:17:03Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-2 ~ 6.1.7-3 

##### eeacms/plone-backend:[6.1.7-3](https://github.com/eea/plone-backend/releases/tag/6.1.7-3)
###### Internal

- chore: build and push amd64+arm64 images from Jenkins

Jenkins builds with buildx, tests the amd64 image, then pushes one
multi-arch tag (latest on master, the git tag on tags) reusing the
tested amd64 layers. The GitHub Actions arm64 workflow is removed. - [valentinab25 - [`141d9a2`](https://github.com/eea/plone-backend/commit/141d9a2b8273bce1ceb6ea222324c4a3176e05c1)]
- chore: drop QEMU install from Jenkinsfile, the agent registers it - [valentinab25 - [`63ad1a3`](https://github.com/eea/plone-backend/commit/63ad1a3a149ceb2ccc5f9503c808575405933b58)]


## [6.1.7-2](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-2) - 2026-12-16T10:00:03Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-1 ~ 6.1.7-2 

##### eeacms/plone-backend:[6.1.7-2](https://github.com/eea/plone-backend/releases/tag/6.1.7-2)
###### Internal

- chore(docker): disable runtime zope.i18n .mo compilation for read-only rootfs (#15) - [Alin Voinea - [`292b5cc`](https://github.com/eea/plone-backend/commit/292b5ccf57fd36842edc2e52883dfade80b16452)]


## [6.1.7-1](https://github.com/eea/freshwater-backend/releases/tag/6.1.7-1) - 2026-12-15T16:04:56Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-3 ~ 6.1.7-1 

##### eeacms/plone-backend:[6.1.7-1](https://github.com/eea/plone-backend/releases/tag/6.1.7-1)
###### Plone

###### Upgrade 6.1.6 ~ 6.1.7 

* Plone [6.1.7](https://plone.org/download/releases/6.1.7)

###### Internal

- Upgrade Plone backend to 6.1.7

Base image plone/plone-backend:6.1.7, fixing the 20261215 security
advisories. Verified on the built image: Products.CMFPlone 6.1.7,
Products.CMFEditions 4.0.8, Products.CMFDiffTool 4.0.6, AccessControl 7.9.

Full container test suite: 11/11 passed on the built image. - [Alin Voinea - [`8be5647`](https://github.com/eea/plone-backend/commit/8be5647b877122a3cb9646e60c710f04e9b49546)]

### Dependency updates

#### Removed packages

##### [eea.api.visualizationutils](https://pypi.org/project/eea.api.visualizationutils/#changelog): 1.4

##### [freshwater.content](https://pypi.org/project/freshwater.content/#changelog): 5.2

### Internal

- Change package sources to GitHub links

Updated package sources to use GitHub links for freshwater.content and visualizationutils. - [Laszlo Cseh -  [`ee63818`](https://github.com/eea/freshwater-backend/commit/ee638185aba4834efd9b3ff213a09be5185c6414)]

## [6.1.6-6](https://github.com/eea/freshwater-backend/releases/tag/6.1.6-6) - 2026-12-15T14:38:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-2 ~ 6.1.6-3 

##### eeacms/plone-backend:[6.1.6-3](https://github.com/eea/plone-backend/releases/tag/6.1.6-3)
###### Internal

- ci(jenkins): build, test and push plone-backend image to Docker Hub from Jenkins

On master push eeacms/plone-backend:latest, on tag builds push the git tag,
only after the tests pass. - [valentinab25 - [`627f99c`](https://github.com/eea/plone-backend/commit/627f99c9670813c5c7da9e77f9cd34de414d2a02)]

### Internal

- ci(jenkins): build, test and push freshwater-backend image to Docker Hub from Jenkins

On master push eeacms/freshwater-backend:latest, on tag builds push the git tag,
only after the tests pass. - [valentinab25 -  [`c770e56`](https://github.com/eea/freshwater-backend/commit/c770e5681768965a9742dc60802a0c3a09028730)]
- ci(jenkins): build and push freshwater-backend-devel image from Jenkins

On master, right after eeacms/freshwater-backend:latest is pushed and while it is
still on the node, build develop/ and push eeacms/freshwater-backend-devel:latest. - [valentinab25 -  [`a8e6b43`](https://github.com/eea/freshwater-backend/commit/a8e6b43f1560693dc9b96836d63cca950ea7a72c)]
- fix(develop): build devel image from eeacms/freshwater-backend:latest

It was pinned to eeacms/plone-backend:6.1.3-13, so the devel image
missed the freshwater add-ons and an up-to-date Plone. - [valentinab25 -  [`ff71e57`](https://github.com/eea/freshwater-backend/commit/ff71e57d612576569ea477fbd979dab0b627a5df)]

## [6.1.6-5](https://github.com/eea/freshwater-backend/releases/tag/6.1.6-5) - 2026-12-09T13:58:25Z

### Internal

- chore: add release_docker.yml - [Laszlo Cseh -  [`020df81`](https://github.com/eea/freshwater-backend/commit/020df8115da9182822247cbf8bb5938b61e6ae47)]

## [6.1.6-4](https://github.com/eea/freshwater-backend/releases/tag/6.1.6-4) - 2026-11-12T00:34:06Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-1 ~ 6.1.6-2 

##### eeacms/plone-backend:[6.1.6-2](https://github.com/eea/plone-backend/releases/tag/6.1.6-2)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.2 ~ 14.3

* Change: Support composed image metadata and alt provenance in image blocks - refs #305021
 [razvanMiu]


## [6.1.6-1](https://github.com/eea/freshwater-backend/releases/tag/6.1.6-1) - 2026-11-10T20:11:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.5-1 ~ 6.1.6-1 

##### eeacms/plone-backend:[6.1.6-1](https://github.com/eea/plone-backend/releases/tag/6.1.6-1)
###### Plone

###### Upgrade 6.1.5 ~ 6.1.6 

* Plone [6.1.6](https://plone.org/download/releases/6.1.6)

###### Internal

- Upgrade Plone backend to 6.1.6

Base image plone/plone-backend:6.1.6, fixing the 20261110 remote code
execution advisory. Verified on the built image: Products.CMFPlone 6.1.6,
Products.CMFEditions 4.0.7, Products.MimetypesRegistry 3.0.2,
plone.batching 2.0.8, plone.restapi 9.15.8 -- the versions named in the
advisory -- plus AccessControl 7.3 -> 7.7 and RestrictedPython 8.3 -> 9.0,
whose guarded_sorted/guarded_tuple/guarded_bytes keep bytes/sorted/tuple/zip
available to restricted code.

No conflicts between constraints.txt and the 6.1.6 dist constraints.
Full container test suite: 11/11 passed on the built image.

Held back on purpose:
- collective.taxonomy==3.1.8dev1 (collective/collective.taxonomy#172 open) - [Alin Voinea - [`3134e39`](https://github.com/eea/plone-backend/commit/3134e39fd2f1e59a0f9b56c1f5484485cd619f50)]


## [6.1.5-1](https://github.com/eea/freshwater-backend/releases/tag/6.1.5-1) - 2026-10-30T11:46:48Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-24 ~ 6.1.5-1 

##### eeacms/plone-backend:[6.1.5-1](https://github.com/eea/plone-backend/releases/tag/6.1.5-1)
###### Plone

###### Upgrade 6.1.4 ~ 6.1.5 

* Plone [6.1.5](https://plone.org/download/releases/6.1.5)

###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.15 ~ 1.16

###### [dnspython](https://pypi.org/project/dnspython/#changelog): 2.8.0 ~ 2.9.1

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.41.0 ~ 0.41.3

###### [greenlet](https://pypi.org/project/greenlet/#changelog): 3.5.0 ~ 3.5.6

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.5.0 ~ 3.6.0

###### [pyasn1](https://pypi.org/project/pyasn1/#changelog): 0.6.3 ~ 0.6.5

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.5 ~ 3.4.8

###### [requests-futures](https://pypi.org/project/requests-futures/#changelog): 1.0.2 ~ 1.1.0

###### [sentry-sdk](https://pypi.org/project/sentry-sdk/#changelog): 2.58.0 ~ 2.73.0

###### Internal

- Upgrade Plone backend to 6.1.5 (#14)

* Upgrade Plone backend to 6.1.5

Base image plone/plone-backend:6.1.5 (last maintenance release of the 6.1 series).

Drop the explicit Products.isurlinportal==3.1.0 install: Plone 6.1.5 already
ships 3.1.0 (verified on the built image), so the security fix from the
20260302 advisory now comes from the base image.

* Upgrade picked pins

Patch/minor bumps within the same major:
python-ldap 3.4.5 -> 3.4.8, collective.exportimport 1.15 -> 1.16,
amqp 5.3.1 -> 5.4.1, dnspython 2.8.0 -> 2.9.1, eventlet 0.41.0 -> 0.41.3,
greenlet 3.5.0 -> 3.5.6, ijson 3.5.0 -> 3.6.0, pyasn1 0.6.3 -> 0.6.5,
requests-futures 1.0.2 -> 1.1.0, sentry-sdk 2.58.0 -> 2.73.0.

Held back on purpose:
- elasticsearch 8.x / elastic-transport 8.x (9.x requires an ES 9 server)
- yafowil stack 4.x (must be upgraded together with pas.plugins.*)
- collective.taxonomy==3.1.8dev1 (collective/collective.taxonomy#172 still open) - [Alin Voinea - [`d2f7142`](https://github.com/eea/plone-backend/commit/d2f71424773f0fc57d1e42a25df7c26e4a40536b)]


## [6.1.4-56](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-56) - 2026-10-30T00:35:48Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-23 ~ 6.1.4-24 

##### eeacms/plone-backend:[6.1.4-24](https://github.com/eea/plone-backend/releases/tag/6.1.4-24)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.1 ~ 14.2

* Feature: enrich serialized internal Image blocks with the permission-safe
 live Image title, lazily classify legacy alt provenance, and remove the
 transient title again during deserialization (issue #305021).
 [razvanMiu]

### Dependency updates

##### [eea.genai.core](https://github.com/eea/eea.genai.core/releases): 1.2 ~ 1.3

* Change: Multimodal enrichers, extensible settings sections, and SSR feature flags
  [razvanMiu]
* Feature: packages can contribute settings sections to both GenAI
  controlpanels through named ``IGenAISettingsSection`` utilities, without
  introducing package-specific dependencies into core.
* Feature: expose explicitly allowlisted feature flags through public
  ``GET @genai-settings`` for frontend SSR. Administrative configuration is
  not included in this response.
* Fix: cap ``fastmcp<4`` and ``mcp<2`` — pydantic-ai 1.107.0 is
  incompatible with the mcp SDK 2.x (``mcp.shared.context.RequestContext``
  was removed) and its unpinned ``fastmcp>=3.3.0`` requirement drifted to
  fastmcp 4.x -> mcp 2.x, breaking the ``pydantic_ai.mcp`` import on fresh
  installs (issue #305021)
* Feature: multimodal prompts — enrichers can now contribute non-text
  content parts (e.g. pydantic_ai ``ImageUrl``) to the agent's user
  prompt via ``Enricher.content_parts()`` (issue #305021)
* Feature: agents can opt in to AI-generated summary markers via the
  ``summary_markers`` config key (issue #305021)
* Feature: agents can cap summary length via the ``max_summary_length``
  config key — generation is retried once when the model overshoots
  (consumed by eea.genai.summary.generate) (issue #305021)
  [razvanMiu refs #305021]

##### [eea.genai.summary](https://github.com/eea/eea.genai.summary/releases): 1.0 ~ 2.1

* Feature: contribute Image AI settings to the shared GenAI controlpanel:
  disabled by default, shared title/alt maximum of 64 characters, and
  description maximum of 500 characters. Both global and Image switches
  must permit generation.
  [razvanMiu refs #305021]
* Feature: apply configured character limits to Image generation prompts
  and validated responses; retry oversized output once, then fail without
  truncation.
  [razvanMiu refs #305021]
* Upgrade: profile 1.0 to 2.0 installs the Image AI registry records only,
  preserving existing settings without purging records or importing dependencies.
  No core upgrade or legacy Image behavior cleanup is included.
  [razvanMiu refs #305021]
* Feature: add stateless ``@image-metadata`` and ``@image-alt`` services.
  The first analyses unpersisted upload bytes and returns validated title and
  description before ordinary Image creation; the second returns a validated,
  non-persisting alt suggestion for an existing Image.
  [razvanMiu refs #305021]
* Security: transient image analysis validates base64, media type, decoded
  size, dimensions, total pixels, MIME/content agreement, and Pillow
  decompression-bomb signals before model invocation. Invalid transient input
  fails closed and unverified original bytes are never sent to the provider.
  [razvanMiu refs #305021]
* Feature: dedicated structured-output ``image_metadata`` and ``image_alt``
  agents return plain marker-free values with bounded lengths and controlled
  output language.
  [razvanMiu refs #305021]
* Change: remove the undeployed Image creation subscriber, Image-specific
  ``llm_summary`` agent coupling, and ``llm_summary`` portal-catalog metadata
  column. Generic behavior-driven summaries remain unchanged for content that
  explicitly provides ``ILLMSummary``.
  [razvanMiu refs #305021]
* Fix: ``@llm-summary-batch`` commits each object individually, validates
  limit/offset, reports detailed status/counts, and isolates per-object
  failures.
  [razvanMiu refs #305021]
* Fix: ``@llm-summary`` and ``@llm-summary-batch`` requests are exempt from
  plone.protect CSRF checks in line with plone.restapi content services.
* Add a handler-only uninstall profile so the add-on can be uninstalled without
  a missing-profile warning.
  [razvanMiu refs #305021]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.1 ~ 14.2

* Feature: enrich serialized internal Image blocks with the permission-safe
  live Image title, lazily classify legacy alt provenance, and remove the
  transient title again during deserialization (issue #305021).
  [razvanMiu]


## [6.1.4-55](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-55) - 2026-10-02T00:55:56Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-22 ~ 6.1.4-23 

##### eeacms/plone-backend:[6.1.4-23](https://github.com/eea/plone-backend/releases/tag/6.1.4-23)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.0 ~ 14.1

* Change: Add children sort_order and sort_on for given portal_types to sort
 [nileshgulia1]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.0 ~ 14.1

* Change: Add children sort_order and sort_on for given portal_types to sort
  [nileshgulia1]


## [6.1.4-54](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-54) - 2026-10-01T00:31:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-21 ~ 6.1.4-22 

##### eeacms/plone-backend:[6.1.4-22](https://github.com/eea/plone-backend/releases/tag/6.1.4-22)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.9 ~ 14.0

* Change: Revert to no subsite logo behavior, not needed 
 [tedw87]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.9 ~ 14.0

* Change: Revert to no subsite logo behavior, not needed 
  [tedw87]


## [6.1.4-53](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-53) - 2026-09-29T23:56:31Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-20 ~ 6.1.4-21 

##### eeacms/plone-backend:[6.1.4-21](https://github.com/eea/plone-backend/releases/tag/6.1.4-21)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.8 ~ 13.9

* Change: Release - Restore subsite expansion adapter for subsite_logo_main
 [tedw87]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.8 ~ 13.9

* Change: Release - Restore subsite expansion adapter for subsite_logo_main
  [tedw87]


## [6.1.4-52](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-52) - 2026-09-26T01:16:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-19 ~ 6.1.4-20 

##### eeacms/plone-backend:[6.1.4-20](https://github.com/eea/plone-backend/releases/tag/6.1.4-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.7 ~ 13.8

* Change: Add Subsite Behaviour, Expose main logo setting in Subsite REST response
 [tedw87]
* Feature: Add support for sort_on and sort_order through portal_actions
 [nileshgulia1]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.7 ~ 13.8

* Change: Add Subsite Behaviour, Expose main logo setting in Subsite REST response
  [tedw87]
* Feature: Add support for sort_on and sort_order through portal_actions
  [nileshgulia1]


## [6.1.4-51](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-51) - 2026-09-18T23:42:40Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-18 ~ 6.1.4-19 

##### eeacms/plone-backend:[6.1.4-19](https://github.com/eea/plone-backend/releases/tag/6.1.4-19)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.4 ~ 6.5

* Fix: Load Publication type values in listing block selection criteria.
 Include an upgrade step to enable vocabulary fetching on existing sites.
 [refs #305522]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.4 ~ 6.5

* Fix: Load Publication type values in listing block selection criteria.
  Include an upgrade step to enable vocabulary fetching on existing sites.
  [refs #305522]


## [6.1.4-49](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-49) - 2026-08-20T00:40:14Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-17 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.9 ~ 13.0

* Fix: Invalidate memoized connector data when provider content changes; TTL
  continues to bound staleness of external data sources.
  [razvanMiu]
* Fix: normalize empty connector-data responses and validate virtual-page
  preload envelopes.
  [razvanMiu]
* Change: document connector payload as public SSR request identity metadata.
  [razvanMiu]
* Change: Move the global ``plone.memoize`` cache policy to
  ``eea.volto.policy``.
  [razvanMiu]


## [6.1.4-47](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-47) - 2026-08-08T23:43:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-15 ~ 6.1.4-16 

##### eeacms/plone-backend:[6.1.4-16](https://github.com/eea/plone-backend/releases/tag/6.1.4-16)
###### Internal

- fix: arm64 image builds on github actions - [Alin Voinea - [`35cd2ff`](https://github.com/eea/plone-backend/commit/35cd2ff11bafcc6b19b5fb2425903f94acbee89b)]


## [6.1.4-46](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-46) - 2026-08-07T10:50:37Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-14 ~ 6.1.4-15 

##### eeacms/plone-backend:[6.1.4-15](https://github.com/eea/plone-backend/releases/tag/6.1.4-15)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.3 ~ 6.4

* Change: Release
 [dobri1408]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.3 ~ 6.4

* Change: Release
  [dobri1408]


## [6.1.4-45](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-45) - 2026-08-06T01:21:44Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-13 ~ 6.1.4-14 

##### eeacms/plone-backend:[6.1.4-14](https://github.com/eea/plone-backend/releases/tag/6.1.4-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.3 ~ 13.4

* Fix: Override ``@@download`` view to return 404 instead of TypeError (500)
 when the content type has no primary file field.
 [avoinea - refs #306552]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.3 ~ 13.4

* Fix: Override ``@@download`` view to return 404 instead of TypeError (500)
  when the content type has no primary file field.
  [avoinea - refs #306552]


## [6.1.4-44](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-44) - 2026-07-29T23:39:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-12 ~ 6.1.4-13 

##### eeacms/plone-backend:[6.1.4-13](https://github.com/eea/plone-backend/releases/tag/6.1.4-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.2 ~ 6.3

* Change: Fix publication_type taxonomy vocabulary - refs #305522
 [avoinea]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.2 ~ 6.3

* Change: Fix publication_type taxonomy vocabulary - refs #305522
  [avoinea]


## [6.1.4-43](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-43) - 2026-07-14T23:59:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-11 ~ 6.1.4-12 

##### eeacms/plone-backend:[6.1.4-12](https://github.com/eea/plone-backend/releases/tag/6.1.4-12)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.1 ~ 6.2

* Change: Replace the generated Publication type taxonomy field with the
 dedicated ``publication_type`` behavior and migrate its catalog and
 search configuration.
 [dobri1408]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.1 ~ 6.2

* Change: Replace the generated Publication type taxonomy field with the
  dedicated ``publication_type`` behavior and migrate its catalog and
  search configuration.
  [dobri1408]

### Internal

- fix: Add betterleaks github action - refs #304517 - [dobri1408 -  [`5e9bd08`](https://github.com/eea/freshwater-backend/commit/5e9bd087aa3b35fa015091f225dd65a3b3ec2c0e)]

## [6.1.4-42](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-42) - 2026-07-14T00:42:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-10 ~ 6.1.4-11 

##### eeacms/plone-backend:[6.1.4-11](https://github.com/eea/plone-backend/releases/tag/6.1.4-11)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.3 ~ 1.4

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.6 ~ 1.7

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.4 ~ 3.5

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.7 ~ 1.8

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.0 ~ 6.1

* Feature: Add the Publication type taxonomy, search configuration,
 content-type behavior activation and CSV content migration report.
 [refs #305522]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 4.0 ~ 4.1

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.4 ~ 8.5

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.3 ~ 1.4

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.1 ~ 3.2

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.2 ~ 13.3

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.5 ~ 1.6

* Change: fix: SonarQube report - refs #305404
 [avoinea]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.8 ~ 12.9

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.6 ~ 1.7

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.0 ~ 6.1

* Feature: Add the Publication type taxonomy, search configuration,
  content-type behavior activation and CSV content migration report.
  [refs #305522]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.4 ~ 2.5

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.2 ~ 13.3

* Change: fix: SonarQube report - refs #305404
  [avoinea]


## [6.1.4-41](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-41) - 2026-07-11T23:40:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-9 ~ 6.1.4-10 

##### eeacms/plone-backend:[6.1.4-10](https://github.com/eea/plone-backend/releases/tag/6.1.4-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.1 ~ 13.2

* Fix: Delegate to collective.exportimport's image serializers when one of its
 export markers is present on the request.
 [claudiaifrim - refs #304938]


## [6.1.4-38](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-38) - 2026-07-07T13:53:04Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-8 ~ 6.1.4-9 

##### eeacms/plone-backend:[6.1.4-9](https://github.com/eea/plone-backend/releases/tag/6.1.4-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.0 ~ 13.1

* Fix: Normalize internal backend URLs (e.g. backend:8080) saved in volto blocks
 by SSR to avoid broken links. Add unit tests for URL normalizer.
 [razvanMiu - refs #305419]


## [6.1.4-37](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-37) - 2026-07-05T23:40:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-7 ~ 6.1.4-8 

##### eeacms/plone-backend:[6.1.4-8](https://github.com/eea/plone-backend/releases/tag/6.1.4-8)
###### Internal

- use postgres 14 - [valentinab25 - [`a94bc84`](https://github.com/eea/plone-backend/commit/a94bc84848c3928f235c3667030b8041a20a06be)]

### Dependency updates

#### New packages

##### [eea.genai.blocks](https://github.com/eea/eea.genai.blocks): 1.0

##### [eea.genai.core](https://github.com/eea/eea.genai.core): 1.2

##### [eea.genai.summary](https://github.com/eea/eea.genai.summary): 1.0

### Internal

- pin eea.genai.* packages to latest versions - [Claudia Ifrim -  [`3d5d9b8`](https://github.com/eea/freshwater-backend/commit/3d5d9b8508748212f2a28aa9237ae4967bc82e29)]
- pin eea.genai.* packages to latest versions - [Claudia Ifrim -  [`d6fb5d6`](https://github.com/eea/freshwater-backend/commit/d6fb5d68eb6e0797af9bbd99d3091dce6e94e4f0)]

## [6.1.4-35](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-35) - 2026-06-25T23:34:35Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-6 ~ 6.1.4-7 

##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
  for scoped serializer adapter registration in eea.volto.policy
  [avoinea - refs #296992]


## [6.1.4-34](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-34) - 2026-06-23T23:39:50Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`75f09e5`](https://github.com/eea/freshwater-backend/commit/75f09e516ac6e3f416531389ce2aed3e06986d6d)]

## [6.1.4-33](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-33) - 2026-06-22T23:45:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`75f09e5`](https://github.com/eea/freshwater-backend/commit/75f09e516ac6e3f416531389ce2aed3e06986d6d)]

## [6.1.4-32](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-32) - 2026-06-21T23:49:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`75f09e5`](https://github.com/eea/freshwater-backend/commit/75f09e516ac6e3f416531389ce2aed3e06986d6d)]

## [6.1.4-31](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-31) - 2026-06-20T23:40:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`75f09e5`](https://github.com/eea/freshwater-backend/commit/75f09e516ac6e3f416531389ce2aed3e06986d6d)]

## [6.1.4-30](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-30) - 2026-06-19T23:39:42Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`75f09e5`](https://github.com/eea/freshwater-backend/commit/75f09e516ac6e3f416531389ce2aed3e06986d6d)]

## [6.1.4-29](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-29) - 2026-06-18T23:44:54Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`75f09e5`](https://github.com/eea/freshwater-backend/commit/75f09e516ac6e3f416531389ce2aed3e06986d6d)]

## [6.1.4-28](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-28) - 2026-06-18T20:30:34Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]

### Internal

- test: increase retrys on tests - [valentinab25 -  [`75f09e5`](https://github.com/eea/freshwater-backend/commit/75f09e516ac6e3f416531389ce2aed3e06986d6d)]

## [6.1.4-27](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-27) - 2026-06-18T17:27:32Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-26](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-26) - 2026-06-18T08:31:58Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-25](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-25) - 2026-06-18T00:48:50Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]
##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-24](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-24) - 2026-06-16T23:37:16Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-23](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-23) - 2026-06-11T23:35:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-22](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-22) - 2026-06-10T23:36:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-21](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-21) - 2026-06-09T23:45:04Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-20](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-20) - 2026-06-08T23:38:01Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-19](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-19) - 2026-06-07T23:39:44Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-18](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-18) - 2026-06-06T23:40:19Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-17](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-17) - 2026-06-05T23:39:33Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-16](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-16) - 2026-06-04T23:35:06Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-15](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-15) - 2026-06-04T09:37:20Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]
##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-14](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-14) - 2026-06-03T23:33:14Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-13](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-13) - 2026-06-02T23:34:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-12](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-12) - 2026-06-01T23:32:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-11](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-11) - 2026-05-31T23:34:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-10](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-10) - 2026-05-30T23:34:26Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-9](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-9) - 2026-05-29T23:31:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-8](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-8) - 2026-05-28T23:38:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-7](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-7) - 2026-05-27T23:36:05Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-5](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-5) - 2026-05-27T00:38:59Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]


## [6.1.4-4](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-4) - 2026-05-22T00:08:38Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-2 ~ 6.1.4-3 

##### eeacms/plone-backend:[6.1.4-3](https://github.com/eea/plone-backend/releases/tag/6.1.4-3)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.4 ~ 12.6

* Fix: Restore Plone 5.2 / Plone 6 compatibility for Scripts/Styles viewlets
 (try scripts/styles modules, fall back to resource)
 [valipod]

* Fix: Point Scripts/Styles viewlets to their split modules (.scripts/.styles)
 [valipod]

###### Internal

- undo Release eea.volto.policy 12.5 - [valentinab25 - [`64cbda6`](https://github.com/eea/plone-backend/commit/64cbda678c004c2ed6a14b29fab9dc69b075d59f)]


## [6.1.4-3](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-3) - 2026-05-08T23:19:04Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.6 ~ 12.7

* Fix: list index out of range
  [avoinea - sentry #420262]


## [6.1.4-2](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-2) - 2026-04-29T15:23:11Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-1 ~ 6.1.4-2 

##### eeacms/plone-backend:[6.1.4-2](https://github.com/eea/plone-backend/releases/tag/6.1.4-2)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.3 ~ 12.4

* Change: Cleanup printf - TeaserBlockSerializerBase._process_data called
 [avoinea]


## [6.1.4-1](https://github.com/eea/freshwater-backend/releases/tag/6.1.4-1) - 2026-04-29T08:51:52Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-21 ~ 6.1.4-1 

##### eeacms/plone-backend:[6.1.4-1](https://github.com/eea/plone-backend/releases/tag/6.1.4-1)
###### Plone

###### Upgrade 6.1.3 ~ 6.1.4 

* Plone [6.1.4](https://plone.org/download/releases/6.1.4)

###### Dependency updates

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.40.3 ~ 0.41.0

###### [greenlet](https://pypi.org/project/greenlet/#changelog): 3.2.4 ~ 3.5.0

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0.post0 ~ 3.5.0

###### [odict](https://pypi.org/project/odict/#changelog): 1.9.0 ~ 2.0.0

###### [plumber](https://pypi.org/project/plumber/#changelog): 1.7 ~ 2.0.0

###### New packages

###### [authomatic](https://pypi.org/project/authomatic/#changelog): 1.3.0

###### [bda-cache](https://pypi.org/project/bda-cache/#changelog): 1.3.0

###### [hurry-filesize](https://pypi.org/project/hurry-filesize/#changelog): 0.9

###### [node-ext-ldap](https://pypi.org/project/node-ext-ldap/#changelog): 2.0.0

###### [node-ext-ugm](https://pypi.org/project/node-ext-ugm/#changelog): 2.0.0

###### [pyasn1](https://pypi.org/project/pyasn1/#changelog): 0.6.3

###### [pyyaml](https://pypi.org/project/pyyaml/#changelog): 6.0.3

###### [sentry-sdk](https://pypi.org/project/sentry-sdk/#changelog): 2.58.0

###### [yafowil-bootstrap](https://pypi.org/project/yafowil-bootstrap/#changelog): 2.0.0a2

###### [yafowil-plone](https://pypi.org/project/yafowil-plone/#changelog): 5.0.0

###### [yafowil-widget-array](https://pypi.org/project/yafowil-widget-array/#changelog): 1.8

###### [yafowil-widget-dict](https://pypi.org/project/yafowil-widget-dict/#changelog): 1.9

###### [yafowil-yaml](https://pypi.org/project/yafowil-yaml/#changelog): 2.1

###### [z3c-jbot](https://pypi.org/project/z3c-jbot/#changelog): 3.1

###### Removed packages

###### [Authomatic](https://pypi.org/project/Authomatic/#changelog): 1.3.0

###### [bda.cache](https://pypi.org/project/bda.cache/#changelog): 1.3.0

###### [five.globalrequest](https://pypi.org/project/five.globalrequest/#changelog): 99.1

###### [hurry.filesize](https://pypi.org/project/hurry.filesize/#changelog): 0.9

###### [node.ext.ldap](https://pypi.org/project/node.ext.ldap/#changelog): 1.2

###### [node.ext.ugm](https://pypi.org/project/node.ext.ugm/#changelog): 1.1

###### [plone.synchronize](https://pypi.org/project/plone.synchronize/#changelog): 1.0.4

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.45.0

###### [yafowil.bootstrap](https://pypi.org/project/yafowil.bootstrap/#changelog): 2.0.0a2

###### [yafowil.plone](https://pypi.org/project/yafowil.plone/#changelog): 5.0.0

###### [yafowil.widget.array](https://pypi.org/project/yafowil.widget.array/#changelog): 1.7

###### [yafowil.widget.dict](https://pypi.org/project/yafowil.widget.dict/#changelog): 1.8

###### [yafowil.yaml](https://pypi.org/project/yafowil.yaml/#changelog): 2.0

###### Internal

- Upgrade Plone backend to 6.1.4 (#13)

* Upgrade Plone backend to 6.1.4

* fix resolutionimpossible

* Upgrade picked pins

---------

Co-authored-by: Alin Voinea <contact@avoinea.com> - [Teodor Voicu - [`b931d07`](https://github.com/eea/plone-backend/commit/b931d07f32827423ddcd971d45579b8f931ccd77)]
- fix: tests - [Alin Voinea - [`29aa349`](https://github.com/eea/plone-backend/commit/29aa3491676062d1733d692dcd4c189aff5d37c0)]
- CHANGELOG.md - [valentinab25 - [`c956dcd`](https://github.com/eea/plone-backend/commit/c956dcdc2b2c4e16b7533164bca11c74cfa848f8)]
- chore: Fix calculate version, remove wrong docs - [valentinab25 - [`20d7419`](https://github.com/eea/plone-backend/commit/20d74190e6c9475c2529be39b1371e7b857d8979)]


## [6.1.3-22](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-22) - 2026-04-22T00:10:49Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-20 ~ 6.1.3-21 

##### eeacms/plone-backend:[6.1.3-21](https://github.com/eea/plone-backend/releases/tag/6.1.3-21)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.2 ~ 12.3

* Change: Rename header settings control panel and add @layout-blocks-duplicates endpoint
 [razvanMiu]


## [6.1.3-21](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-21) - 2026-04-18T00:17:58Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-19 ~ 6.1.3-20 

##### eeacms/plone-backend:[6.1.3-20](https://github.com/eea/plone-backend/releases/tag/6.1.3-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.1 ~ 12.2

* Change: update default registry
 [razvanMiu]


## [6.1.3-20](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-20) - 2026-04-17T00:16:51Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-18 ~ 6.1.3-19 

##### eeacms/plone-backend:[6.1.3-19](https://github.com/eea/plone-backend/releases/tag/6.1.3-19)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.0 ~ 12.1

* Change: Change header defaults
 [razvanMiu]


## [6.1.3-19](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-19) - 2026-04-16T00:20:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-17 ~ 6.1.3-18 

##### eeacms/plone-backend:[6.1.3-18](https://github.com/eea/plone-backend/releases/tag/6.1.3-18)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
 [avoinea]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
  [avoinea]


## [6.1.3-18](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-18) - 2026-04-15T00:22:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-16 ~ 6.1.3-17 

##### eeacms/plone-backend:[6.1.3-17](https://github.com/eea/plone-backend/releases/tag/6.1.3-17)
###### Dependency updates

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.3 ~ 3.4

* Change: Add unit tests for serializer blocks logic
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.5 ~ 1.7

* Change: Add unit tests for isTrue function
 [avoinea]

* Change: Add unit tests for isTrue function
 [avoinea]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.7 ~ 2.8

* Change: feat: Add integration tests for @geolocation REST API views
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.3 ~ 8.4

* Change: Add integration tests for captchakey and CaptchaVerify
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.4 ~ 12.0

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.5 ~ 12.6

* Change: Add unit tests for queryparser and queryfilter modules
  [avoinea]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.2 ~ 2.3

* Change: Add unit tests for utils, io_csv, and io_json modules
  [avoinea]

### Internal

- chore: [JENKINSFILE] skip counting beta versions - [valentinab25 -  [`381107b`](https://github.com/eea/freshwater-backend/commit/381107b82fe9887305447207a4b2e3b1f0970e72)]

## [6.1.3-17](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-17) - 2026-03-26T01:25:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-15 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]


## [6.1.3-16](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-16) - 2026-03-07T01:09:21Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-14 ~ 6.1.3-15 

##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]


## [6.1.3-15](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-15) - 2026-03-05T01:20:25Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-13 ~ 6.1.3-14 

##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]


## [6.1.3-14](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-14) - 2026-03-02T15:48:27Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-11 ~ 6.1.3-13 

##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
  [dobri1408 - refs #282886]

#### New packages

##### [node](https://pypi.org/project/node/#changelog): 1.2.3

##### [node.ext.zodb](https://pypi.org/project/node.ext.zodb/#changelog): 1.6

### Internal

- Update Dockerfile base image to version 6.1.3-12

Updated base image version and added dependencies. - [dobri1408 -  [`0bb30aa`](https://github.com/eea/freshwater-backend/commit/0bb30aa200f0529091fa3b4315161df991725860)]
- (fix): pin node==1.2.3 and node.ext.zodb==1.6 to fix yafowil compatibility - [Claudia Ifrim -  [`ca5051e`](https://github.com/eea/freshwater-backend/commit/ca5051ed2b6e1886bac624b884343b5bef0b39ab)]
- (chore): update Dockerfile base image to version 6.1.3-13 - [Claudia Ifrim -  [`73773dd`](https://github.com/eea/freshwater-backend/commit/73773ddabb84c417f04fdb2f5df4bb4f0507a464)]

## [6.1.3-13](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-13) - 2026-01-28T14:20:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-10 ~ 6.1.3-11 

##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]


## [6.1.3-12](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-12) - 2026-01-28T00:19:58Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.4 ~ 12.5

* Change: Release
  [laszlocseh]


## [6.1.3-11](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-11) - 2025-12-23T00:52:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-9 ~ 6.1.3-10 

##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]


## [6.1.3-10](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-10) - 2025-12-22T10:15:46Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-8 ~ 6.1.3-9 

##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]


## [6.1.3-9](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-9) - 2025-12-22T01:11:17Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-7 ~ 6.1.3-8 

##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]


## [6.1.3-8](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-8) - 2025-12-10T00:20:55Z

### Dependency updates

##### [eea.api.visualizationutils](https://pypi.org/project/eea.api.visualizationutils/#changelog): 1.3 ~ 1.4


## [6.1.3-7](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-7) - 2025-12-04T18:50:09Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-6 ~ 6.1.3-7 

##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]


## [6.1.3-5](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-5) - 2025-11-19T16:16:29Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-5 ~ 6.1.3-6 

##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]


## [6.1.3-4](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-4) - 2025-11-18T18:08:34Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-4 ~ 6.1.3-5 

##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]


## [6.1.3-3](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-3) - 2025-11-18T16:41:36Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-3 ~ 6.1.3-4 

##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]

### Dependency updates

##### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.0 ~ 2.1

* Change: Replace Python linting to ruff
  [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
  [mihaidobrescu1111 = refs #293593]


## [6.1.3-2](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-2) - 2025-11-17T13:22:07Z

### Plone

#### Downgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3 ~ 6.1.3-3 


### Internal

- Update base image version in Dockerfile - [Laszlo Cseh -  [`93978d4`](https://github.com/eea/freshwater-backend/commit/93978d478c0c98e85580d2e39878df9f1ec52c2c)]

## [6.1.3-1](https://github.com/eea/freshwater-backend/releases/tag/6.1.3-1) - 2025-10-29T00:54:26Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-21 ~ 6.1.3-2 

##### eeacms/plone-backend:[6.1.3-2](https://github.com/eea/plone-backend/releases/tag/6.1.3-2)
###### Internal

- chore(dev): use Plone 6.1.3 in dev environments - [nileshgulia1 - [`5357f4e`](https://github.com/eea/plone-backend/commit/5357f4e82fbd3a95ab28be14ba6a5cc0ace806c7)]
- fix: provide more retries time - [nileshgulia1 - [`a409531`](https://github.com/eea/plone-backend/commit/a409531778238b04f36be8fbd63ca7ad835a79a0)]
- fix(flaky-tests): provide more retries in tests - [nileshgulia1 - [`ea12247`](https://github.com/eea/plone-backend/commit/ea12247f43adc81b12a8d4886ab508b329314af6)]
- fix(flaky-tests): more tests - [nileshgulia1 - [`fc467af`](https://github.com/eea/plone-backend/commit/fc467afe0f927320b8759afaaca8842282103acf)]
##### eeacms/plone-backend:[6.1.3-1](https://github.com/eea/plone-backend/releases/tag/6.1.3-1)
###### Plone

###### Upgrade 6.0.15 ~ 6.1.3 

* Plone [6.1.3](https://plone.org/download/releases/6.1.3)
* Plone [6.1.2](https://plone.org/download/releases/6.1.2)
* Plone [6.1.1](https://plone.org/download/releases/6.1.1)
* Plone [6.1.1rc2](https://plone.org/download/releases/6.1.1rc2)
* Plone [6.1.1rc1](https://plone.org/download/releases/6.1.1rc1)
* Plone [6.1.0](https://plone.org/download/releases/6.1.0)
* Plone [6.1.0rc1](https://plone.org/download/releases/6.1.0rc1)
* Plone [6.1.0b2](https://plone.org/download/releases/6.1.0b2)
* Plone [6.1.0b1](https://plone.org/download/releases/6.1.0b1)
* Plone [6.1.0a5](https://plone.org/download/releases/6.1.0a5)
* Plone [6.1.0a4](https://plone.org/download/releases/6.1.0a4)
* Plone [6.1.0a3](https://plone.org/download/releases/6.1.0a3)
* Plone [6.1.0a2](https://plone.org/download/releases/6.1.0a2)
* Plone [6.1.0a1](https://plone.org/download/releases/6.1.0a1)
* Plone [6.1.0a1.dev0](https://plone.org/download/releases/6.1.0a1.dev0)

###### Dependency updates

###### [dnspython](https://pypi.org/project/dnspython/#changelog): 2.7.0 ~ 2.8.0

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.39.1 ~ 0.40.3

###### [greenlet](https://pypi.org/project/greenlet/#changelog): 3.1.1 ~ 3.2.4

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.3.0 ~ 3.4.0

###### [yafowil.plone](https://pypi.org/project/yafowil.plone/#changelog): 5.0.0a2 ~ 5.0.0

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 2.0 ~ 3.1

###### Downgrades 

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1 ~ 3.1.7

###### New packages

###### [requests-futures](https://pypi.org/project/requests-futures/#changelog): 1.0.2

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1

###### Removed packages

###### [pyasn1](https://pypi.org/project/pyasn1/#changelog): 0.4.2

###### [pyasn1-modules](https://pypi.org/project/pyasn1-modules/#changelog): 0.4.2

###### [sentry-sdk](https://pypi.org/project/sentry-sdk/#changelog): 1.45.0

###### Internal

- feat: Upgrade to plone 6.1.3 - [Nilesh - [`8c4663f`](https://github.com/eea/plone-backend/commit/8c4663f623dfce260c8917f025aed1907705bdd5)]

### Internal

- chore: fix tests for plone 6.1 - [nileshgulia1 -  [`1bc7a47`](https://github.com/eea/freshwater-backend/commit/1bc7a477d3581719298469a4db5b5f8f68fc7cad)]

## [6.0.15-14](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-14) - 2025-10-25T00:09:45Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-20 ~ 6.0.15-21 

##### eeacms/plone-backend:[6.0.15-21](https://github.com/eea/plone-backend/releases/tag/6.0.15-21)
###### Dependency updates

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.1 ~ 8.2

* Change: Fix: use plone.volto:default profile instead of default-homepage
 [nileshgulia1]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.0 ~ 9.1

* Fix: tests for Plone 5
 [ichim-david - refs #292589]


## [6.0.15-13](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-13) - 2025-10-23T23:57:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-19 ~ 6.0.15-20 

##### eeacms/plone-backend:[6.0.15-20](https://github.com/eea/plone-backend/releases/tag/6.0.15-20)
###### Internal

- fix: security CVE vulnerability on lib2xml - [nileshgulia1 - [`f7b734c`](https://github.com/eea/plone-backend/commit/f7b734c11b574ee0018c26864e4ce5e44001eb89)]


## [6.0.15-12](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-12) - 2025-10-08T17:10:38Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-18 ~ 6.0.15-19 

##### eeacms/plone-backend:[6.0.15-19](https://github.com/eea/plone-backend/releases/tag/6.0.15-19)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.4 ~ 9.0

* Fix: teaser block serializer to not clear href for non-http urls
 [ichim-david - refs #292589]
* Breaking: drop testing for Plone 5 that used plone.restapi 8.x
 Version 8 was deprecated in 2023
 [ichim-david - refs #292589]


## [6.0.15-11](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-11) - 2025-09-23T08:57:47Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]

### Internal

- chore: Count only numbered releases ( skip demo, alpha, rc) - [valentinab25 -  [`b0a4d03`](https://github.com/eea/freshwater-backend/commit/b0a4d03028edd60d86368bc34da4004dd6b113c7)]

## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-23T07:26:30Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-22T23:13:36Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-21T23:15:28Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-20T23:15:27Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-19T23:15:32Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-18T23:15:03Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-17T23:14:37Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-16T23:16:13Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-15T23:14:37Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-14T23:16:20Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-13T23:14:43Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-12T23:14:34Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-11T23:15:26Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-10T23:15:50Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-09T23:14:44Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-08T23:16:31Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-07T23:14:55Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-06T23:14:56Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-05T23:14:17Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-04T23:14:24Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-03T23:14:51Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-02T23:16:20Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-09-01T23:15:32Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-31T23:16:30Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-30T23:16:20Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-29T23:14:46Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-28T23:13:15Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-28T09:46:06Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.3

* Fix: Broken release

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-27T23:15:02Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.2

* Change: fix csv file data decoding
  [razvanMiu]

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-27T15:38:13Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.1

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-27T14:57:33Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.1

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-) - 2025-08-27T14:29:52Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.0 ~ 12.1

* Change: Add upgrade steps for version 12.x
  [razvanMiu]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.9 ~ 2.0

* Change: fix csv file data decoding
  [razvanMiu]

##### [freshwater.content](https://github.com/eea/freshwater.content/releases): 4.8 ~ 4.9

* Change: Release
  [laszlocseh]


## [6.0.15-9](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-9) - 2025-08-20T23:48:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-17 ~ 6.0.15-18 

##### eeacms/plone-backend:[6.0.15-18](https://github.com/eea/plone-backend/releases/tag/6.0.15-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.3 ~ 8.4

* Change: feat: Control Navigation Settings TTW - refs #288509
 [avoinea]


## [6.0.15-8](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-8) - 2025-08-20T16:56:40Z

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.8 ~ 1.9

* Change: Limit delimiters to specific characters
  [razvanMiu]


## [6.0.15-7](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-7) - 2025-08-20T16:16:48Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-16 ~ 6.0.15-17 

##### eeacms/plone-backend:[6.0.15-17](https://github.com/eea/plone-backend/releases/tag/6.0.15-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.2 ~ 8.3

* Change: Release
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 1.7 ~ 1.8

* Change: fix 'no data provided' soer indicator
  [razvanMiu]


## [6.0.15-6](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-6) - 2025-08-11T23:45:01Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-15 ~ 6.0.15-16 

##### eeacms/plone-backend:[6.0.15-16](https://github.com/eea/plone-backend/releases/tag/6.0.15-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.1 ~ 8.2

* Change: Release with an older python 3 version
 [valentinab25]


## [6.0.15-4](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-4) - 2025-08-05T23:45:44Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-14 ~ 6.0.15-15 

##### eeacms/plone-backend:[6.0.15-15](https://github.com/eea/plone-backend/releases/tag/6.0.15-15)
###### Internal

- the username is not eeacms - [valentinab25 - [`38093a9`](https://github.com/eea/plone-backend/commit/38093a9f5222ec3642c79fb65ebf12e836da7009)]


## [6.0.15-3](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-3) - 2025-08-05T08:48:57Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-13 ~ 6.0.15-14 

##### eeacms/plone-backend:[6.0.15-14](https://github.com/eea/plone-backend/releases/tag/6.0.15-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 8.0 ~ 8.1

* Change: fix(upgrade): for images, allowing also to run @@image-migrate script
 [ichim-david]


## [6.0.15-2](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-2) - 2025-08-04T09:37:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.0.15-12 ~ 6.0.15-13 

##### eeacms/plone-backend:[6.0.15-13](https://github.com/eea/plone-backend/releases/tag/6.0.15-13)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 7.2 ~ 8.0

* Create method to update all backend:8080 to resolveuid
 [dobri1408 - refs #290024]
* Feature: added migration script for `item`, `teaser` and `hero`
 to new attachedimage array of object like object_browser widget
 [ichim-david refs #254622]

### Internal

- chore: add tests - [valentinab25 -  [`0058244`](https://github.com/eea/freshwater-backend/commit/0058244bae8825f95fe06c9679f8c8506cf552be)]
- test: fix message check - [valentinab25 -  [`e83a2ae`](https://github.com/eea/freshwater-backend/commit/e83a2ae34f53c6a08a4c419e80af1cba0635df22)]
- add sleep to wait for test - [valentinab25 -  [`f4e2bc7`](https://github.com/eea/freshwater-backend/commit/f4e2bc710f06286448fa5adc240790e5736fea7e)]

## [6.0.15-1](https://github.com/eea/freshwater-backend/releases/tag/6.0.15-1) - 2025-07-31T13:48:45Z

### Plone

#### Downgrade [eeacms/plone-backend](https://github.com/eea/plone-backend):  ~ 6.0.15-12 


### Dependency updates

#### New packages

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector): 11.5

##### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata): 5.3

##### [freshwater.content](https://github.com/eea/freshwater.content): 4.7

##### [mo-future](https://pypi.org/project/mo-future/#changelog): 7.584.24095

##### [mo-imports](https://pypi.org/project/mo-imports/#changelog): 7.584.24095

##### [mo-parsing](https://pypi.org/project/mo-parsing/#changelog): 8.650.24172

##### [mo-sql-parsing](https://pypi.org/project/mo-sql-parsing/#changelog): 10.651.24172

### Internal

- Merge branch 'master' into develop - [Claudia Ifrim -  [`9732ec2`](https://github.com/eea/freshwater-backend/commit/9732ec2b43a785bdd67f184a5594def7962bf9ab)]
- Update eea.coremetadata in site.cfg - [Laszlo Cseh -  [`d18120b`](https://github.com/eea/freshwater-backend/commit/d18120b9de2c8f86cccc6a48ab2096351bc31319)]
- Remove eea.coremetadata from site.cfg - [Laszlo Cseh -  [`e70a3b8`](https://github.com/eea/freshwater-backend/commit/e70a3b8f32ede26a663351d5c07e475331e9d193)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`4764536`](https://github.com/eea/freshwater-backend/commit/4764536e335be30dac03b672760a35570369899f)]
- Update site.cfg - [Olimpiu Rob -  [`0a41185`](https://github.com/eea/freshwater-backend/commit/0a41185ff743e2c1f5650e760868a4861d597c1f)]
- Merge branch 'master' into develop - [Olimpiu Rob -  [`6918fca`](https://github.com/eea/freshwater-backend/commit/6918fcaf0ed01fc8c1e38d32909ce4fe2a0d6e65)]
- Update site.cfg - [Olimpiu Rob -  [`2950cb2`](https://github.com/eea/freshwater-backend/commit/2950cb261389a0b8c0d3430ce1413954e79dae58)]
- Merge branch 'master' into develop - [Olimpiu Rob -  [`fd983bc`](https://github.com/eea/freshwater-backend/commit/fd983bc14e3f8d87f6d36e738aa4454fbf522ab4)]
- Merge branch 'master' into develop - [Krisztina Elekes -  [`c80a92b`](https://github.com/eea/freshwater-backend/commit/c80a92b68f7875f9268bddbaf27261080ad1308e)]
- Update site.cfg - upgrade eea.volto.policy to 3.2 - [Claudia Ifrim -  [`568287d`](https://github.com/eea/freshwater-backend/commit/568287d257d3da0442d959687b40fbcdcb6439d6)]
- Merge branch 'master' into develop - [Nilesh -  [`ab9ee4f`](https://github.com/eea/freshwater-backend/commit/ab9ee4f37d32754d9b0bf49f3ed1ef10f6dd77de)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`b0f1dea`](https://github.com/eea/freshwater-backend/commit/b0f1dea95ddc1c6571f311ca8a2355b72a0df744)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`1353a90`](https://github.com/eea/freshwater-backend/commit/1353a9085a052e3ff9e5dd29c7d2467de97237f0)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`b7279bd`](https://github.com/eea/freshwater-backend/commit/b7279bd2df1e361040dd2063abdd979322ffa8b1)]
- Update site.cfg -  update plone.restapi to latest version - remove slots branch - [Claudia Ifrim -  [`e03d163`](https://github.com/eea/freshwater-backend/commit/e03d1636630eb3036a94a088ab9748affbf3d5ad)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`92981c3`](https://github.com/eea/freshwater-backend/commit/92981c3005d98b40a6ae4b25a7c9affe2a73a4ee)]
- Update site.cfg - remove plone.restapi from auto-checkout - [Claudia Ifrim -  [`de9ba22`](https://github.com/eea/freshwater-backend/commit/de9ba225f7776021d96b8928a97d8dbf89275ca1)]
- Update site.cfg - upgrade plone.rest from 2.0.1 to 4.1.3 - [Claudia Ifrim -  [`92ed266`](https://github.com/eea/freshwater-backend/commit/92ed266db8c0f17f6a4629f4aa75f8ead4712fa2)]
- Update plone.restapi from 9.6.0 to 9.6.1 - [Claudia Ifrim -  [`feb2e50`](https://github.com/eea/freshwater-backend/commit/feb2e50a3af6eeb2d5388f0680bd9d324bd7bfa2)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`3c833f4`](https://github.com/eea/freshwater-backend/commit/3c833f46930aa1914fb298d5a7b411dd832d4859)]
- Merge branch 'master' into develop - [Nilesh -  [`6658c1f`](https://github.com/eea/freshwater-backend/commit/6658c1fd4e930a2197fa956af72b8d032deaa44a)]
- Update mo-sql-parsing version in site.cfg - [Laszlo Cseh -  [`bd8ee23`](https://github.com/eea/freshwater-backend/commit/bd8ee23566dfc0d1183f4f97dc2bfac88869b034)]
- Fix site.cfg - [Laszlo Cseh -  [`8a06097`](https://github.com/eea/freshwater-backend/commit/8a06097459af1fc7f253183acd974e9188beaff0)]
- Downgrade eea.volto.policy version in site.cfg - [Laszlo Cseh -  [`0f40424`](https://github.com/eea/freshwater-backend/commit/0f404247109ebda34c25073fb1435d8db6c46aa9)]
- Update site.cfg - [Laszlo Cseh -  [`9952841`](https://github.com/eea/freshwater-backend/commit/9952841ad6294e2c4c22f556f27b9d6693744023)]
- Update site.cfg - [Laszlo Cseh -  [`620e3bc`](https://github.com/eea/freshwater-backend/commit/620e3bcaa5dc587166c62c164bf82f4e166070d1)]
- Update plone.volto = 4.1.0 in site.cfg - [Laszlo Cseh -  [`f8dd39f`](https://github.com/eea/freshwater-backend/commit/f8dd39f2478a7dc1ce93f5a46b18cb40ff2f2502)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`c4e5852`](https://github.com/eea/freshwater-backend/commit/c4e5852a8f8ca14b4a749744abc62381a82cfa80)]
- Update site.cfg - [Laszlo Cseh -  [`07cc8b3`](https://github.com/eea/freshwater-backend/commit/07cc8b30d03b65463de32cc6f901af7b3779bc2d)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`3251aab`](https://github.com/eea/freshwater-backend/commit/3251aabbc25d3886bf5336b89de89fd4947d380e)]
- Update site.cfg - [Laszlo Cseh -  [`0652fe7`](https://github.com/eea/freshwater-backend/commit/0652fe7bf00de4f89fdaa7fefcf2d52bed41d570)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`8041430`](https://github.com/eea/freshwater-backend/commit/8041430f6adfb1a2e8b6c1c07b083d3c64de8ae2)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`bc5daba`](https://github.com/eea/freshwater-backend/commit/bc5daba4a6e04455adde529e6a904226710e97b8)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`3c8dc12`](https://github.com/eea/freshwater-backend/commit/3c8dc121cf155cf883c5387349779c91bcb465f4)]
- Update Jenkinsfile and remove devel tests - [Laszlo Cseh -  [`7bed519`](https://github.com/eea/freshwater-backend/commit/7bed519327acec84bffd4c05fd65ac2e11140adc)]
- Merge branch 'master' into develop - [Laszlo Cseh -  [`76cc8c8`](https://github.com/eea/freshwater-backend/commit/76cc8c8e11ab12bfc704eb9fb0229f2f4907980d)]
- init plone 6 - [laszlocseh -  [`d1d9047`](https://github.com/eea/freshwater-backend/commit/d1d9047276461044a7949aa53bb19e65377451fd)]
- pin version of eea.api.dataconnector to 11.5 (pin for volto-plotlycharts 11.0.2) - [Claudia Ifrim -  [`b82fda2`](https://github.com/eea/freshwater-backend/commit/b82fda2741421e8dab3c039f8e65732af3656569)]
- update requirements - [laszlocseh -  [`eb415c6`](https://github.com/eea/freshwater-backend/commit/eb415c66a44da2092165f37045ba2ad9b3ece6e1)]
- update versions in constrains.txt - [laszlocseh -  [`18c4b4a`](https://github.com/eea/freshwater-backend/commit/18c4b4a6470640b11c6ac7803aa12856553d8892)]
- update constraints - [laszlocseh -  [`d74b085`](https://github.com/eea/freshwater-backend/commit/d74b0850377e565c26be7ea4087865c1c7e855ed)]
- fix typo in Jenkinsfile - [Laszlo Cseh -  [`c7008ac`](https://github.com/eea/freshwater-backend/commit/c7008ac4641bd7d43103b60b798354fc0b8e4b67)]
- Merge from Plone6 - [laszlocseh -  [`d5a20c0`](https://github.com/eea/freshwater-backend/commit/d5a20c040060b795b7fb9f5a34cbbfed1cb3ea5a)]
- Delete site.cfg - [Laszlo Cseh -  [`030f9c4`](https://github.com/eea/freshwater-backend/commit/030f9c42ea5fc4ea3d9bb27d8d86337e71f4d904)]
- Update Jenkinsfile - [Laszlo Cseh -  [`b683f31`](https://github.com/eea/freshwater-backend/commit/b683f314273ce9dbdcc6bf945f9386c380c542c4)]
- Merge branch 'plone6' into develop - [laszlocseh -  [`75f4d24`](https://github.com/eea/freshwater-backend/commit/75f4d24a00c2ab16f5f7bc6452851173726c97d8)]
- Merge branch 'develop' of ssh://github.com/eea/freshwater-backend into develop - [laszlocseh -  [`646b9d1`](https://github.com/eea/freshwater-backend/commit/646b9d1278a4bfe943acc2f31d3e5d9fd86629e5)]
- chore: Jenkins add tests, use eea-website-backend as a template - [valentinab25 -  [`4e6b9a5`](https://github.com/eea/freshwater-backend/commit/4e6b9a575129426808e1d01c59b15adcb9879189)]
- chore: Add changelog file - [valentinab25 -  [`b1e893e`](https://github.com/eea/freshwater-backend/commit/b1e893e665e380b4b06f21d2ed0203611b5332d6)]
- Merge branch 'master' of github.com:eea/freshwater-backend - [valentinab25 -  [`057f30c`](https://github.com/eea/freshwater-backend/commit/057f30c029f1cf9463bff179eef786e34d438a57)]

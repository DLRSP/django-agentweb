=========
Changelog
=========

.. towncrier release notes start

agentweb 0.1.4 (2026-12-20)
===========================

No significant changes.


agentweb 0.1.3 (2026-12-16)
===========================

No significant changes.


agentweb 0.1.2 (2026-12-03)
===========================

No significant changes.


agentweb 0.1.1 (2026-11-29)
===========================

Features
--------

- Added ``/.well-known/mcp/server-card.json`` (MCP Server Card) linked from
  ``ai-catalog.json``, and tightened Core readiness contracts for WebMCP safety
  hints and lodging Offer / UnitPriceSpecification JSON-LD.
- Configuration uses ``APP_CONFIG["agentweb"]`` (shared package settings pattern),
  with an optional top-level ``AGENTWEB`` dict override for tests and migrations.
- Discovery adds ARD ``/.well-known/ai-catalog.json`` (specVersion 1.0, CORS ``*``)
  alongside the existing agent descriptor. WebMCP realigned to browser-native
  registration (``{% webmcp_register %}`` + ``webmcp.js`` for
  ``navigator.modelContext``); HTTP tool invoke is an opt-in remote bridge
  (``REMOTE_BRIDGE``, default off).
- Discovery middleware emits Link/ai-catalog and Permissions-Policy tools=(self)
  when WebMCP is on. CAP Lite Product/Offer helpers under ``agentweb.commerce``.
  Declarative WebMCP form attributes via ``{% webmcp_form_attrs %}``.
- Initial package scaffold: core ``agentweb`` app with per-site activation
  (``APP_CONFIG["agentweb"]`` + feature flags) and sub-apps for the five agent-web
  domains — readability (``llms.txt``), structured data (Schema.org/JSON-LD),
  agent discovery (``/.well-known``), WebMCP tools, agentic commerce/booking and
  SDF. Domains are opt-in per site and default to off.
- JSON-LD profile stack: generic builders (Organization/WebSite/WebPage/
  Article/Breadcrumb/FAQ + lodging multi-type), ``build_graph`` with ``@id``
  dedupe, profile registry (MVP + additive recipe/person/local_business/review),
  and price-accuracy helper. Native-only; no new runtime extras.
- LLMS editorial content can be managed in Django admin (``LlmsDocument`` per
  site and language) while feature flags stay in ``APP_CONFIG["agentweb"]``.
  Settings ``TITLE`` / ``DESCRIPTION`` / ``BODY`` / ``SECTIONS`` remain the
  fallback when no database row exists.
- Readability domain matured: ``text/plain`` Content-Type, H1+blockquote
  templates, curated ``SECTIONS`` with ``EXCLUDE_PATTERNS``, language-keyed
  cache + ``Vary``/``Content-Language``, ``/{lang}/llms.txt`` via i18n_patterns,
  and ``generate_llms_txt`` under ``agentweb.management``.
- Ship per-env ``requirements/py*-django*.txt`` locks in the package wheel and
  enable CI wheel-lock assertion for tox matrix installs.


Improved Documentation
----------------------

- Document PyPI install path and badge now that ``django-agentweb`` is published.


Unreleased
==========

Initial package scaffold of ``django-agentweb``.
See ``news/`` for in-progress change fragments.

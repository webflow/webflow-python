# Reference
## Token
<details><summary><code>client.token.<a href="src/webflow/token/client.py">authorized_by</a>() -> AuthorizedUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Information about the Authorized User

Required Scope | `authorized_user:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.token.authorized_by()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.token.<a href="src/webflow/token/client.py">introspect</a>() -> Authorization</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Information about the authorization token

<Note>Access to this endpoint requires a bearer token from either a [Data Client App](/data/docs/data-clients/getting-started), a [Workspace token](/data/reference/authentication/workspace-token), or a [Site token](/data/reference/authentication/site-token).</Note>

<Note>The `application` object is only returned for tokens issued to an OAuth app. For tokens without an OAuth app, such as Site and Workspace API tokens (`grantType: client_credentials`), the response omits `application`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.token.introspect()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Workspaces
<details><summary><code>client.workspaces.<a href="src/webflow/workspaces/client.py">list</a>() -> Workspaces</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the workspaces the token can access, including each workspace's ID. Use this endpoint to find the `workspace_id` that other workspace endpoints require.

The response includes the workspaces granted to the token, plus the workspace that owns each site granted to the token. It returns only active workspaces (not archived, deleted, or draft) and isn't paginated.

<Note>This endpoint supports workspace API tokens and Data Client apps.</Note>

Required scope | `workspace:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.workspaces.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites
<details><summary><code>client.sites.<a href="src/webflow/sites/client.py">create</a>(...) -> Site</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a site.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `workspace:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.create(
    workspace_id="580e63e98c9a982ac9b8b741",
    name="The Hitchhiker\'s Guide to the Galaxy",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_id:** `str` — Unique identifier for a Workspace. Find it with [List Workspaces](/data/reference/enterprise/workspace-management/list) (workspace API tokens and Data Client apps), or with `authorization.authorizedTo.workspaceIds` from [Get Authorization Info](/data/reference/token/introspect). With a site token, read `workspaceId` from [Get Site](/data/reference/sites/get).
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of the site
    
</dd>
</dl>

<dl>
<dd>

**template_name:** `typing.Optional[str]` — The workspace or marketplace template to use
    
</dd>
</dl>

<dl>
<dd>

**parent_folder_id:** `typing.Optional[str]` — MegaDodo Publications - Potential Book Ideas
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.<a href="src/webflow/sites/client.py">list</a>() -> Sites</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List of all sites the provided access token is able to access.

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.<a href="src/webflow/sites/client.py">get</a>(...) -> Site</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get details of a site.

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.get(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.<a href="src/webflow/sites/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a site.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.delete(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.<a href="src/webflow/sites/client.py">update</a>(...) -> Site</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a site.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.update(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the site
    
</dd>
</dl>

<dl>
<dd>

**parent_folder_id:** `typing.Optional[str]` — The parent folder ID of the site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.<a href="src/webflow/sites/client.py">get_custom_domain</a>(...) -> Domains</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a list of all custom domains related to site.

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.get_custom_domain(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.<a href="src/webflow/sites/client.py">publish</a>(...) -> SitesPublishResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Publishes a site or an individual page to one or more domains.
If multiple individual pages are published to staging, publishing from staging to production publishes all staged changes.

To publish to a specific custom domain, use the domain IDs from the [Get Custom Domains](/data/reference/sites/get-custom-domain) endpoint.

You must include at least one of the `customDomains` or `publishToWebflowSubdomain` properties in the request body.

To publish an individual page instead of the entire site, provide the ID of the page in the `pageId` parameter.

<Note title="Rate limit: 1 publish per minute">This endpoint has a specific rate limit of one successful publish queue per minute.</Note>

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.publish(
    site_id="580e63e98c9a982ac9b8b741",
    custom_domains=[
        "660c6449dd97ebc7346ac629",
        "660c6449dd97ebc7346ac62f"
    ],
    publish_to_webflow_subdomain=False,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**custom_domains:** `typing.Optional[typing.List[str]]` — Array of Custom Domain IDs to publish
    
</dd>
</dl>

<dl>
<dd>

**publish_to_webflow_subdomain:** `typing.Optional[bool]` — Choice of whether to publish to the default Webflow Subdomain
    
</dd>
</dl>

<dl>
<dd>

**page_id:** `typing.Optional[str]` — The ID of the page to publish
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Optimize
<details><summary><code>client.optimize.<a href="src/webflow/optimize/client.py">list</a>() -> OptimizeReferenceListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the `optimizeId` values the provided access token can access, and the resource each one comes from, such as a Webflow site or a non-Webflow site. Use an `optimizeId` with the other Optimize endpoints.

Results are sorted by `optimizeId` and aren't paginated.

Webflow sites accept OAuth app tokens and Site API tokens. Non-Webflow sites that use Optimize accept only OAuth app tokens, including tokens authorized for a whole workspace.

<Warning title="Optimize required">This endpoint requires a Webflow site with the Optimize add-on, or a non-Webflow site that uses Optimize.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Optimize request in flight at a time, across all Optimize endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.optimize.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Collections
<details><summary><code>client.collections.<a href="src/webflow/collections/client.py">list</a>(...) -> CollectionList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List of all Collections within a Site.

Required scope | `cms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.list(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="src/webflow/collections/client.py">create</a>(...) -> Collection</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a Collection for a site with collection fields.

Each collection includes the required _name_ and _slug_ fields, which are generated automatically. You can update the `displayName` of these fields, but the slug for them cannot be changed. Fields slugs are automatically converted to lowercase. Spaces in slugs are replaced with hyphens.

Required scope | `cms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, StaticField
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.create(
    site_id="580e63e98c9a982ac9b8b741",
    display_name="Blog Posts",
    singular_name="Blog Post",
    slug="posts",
    fields=[
        StaticField(
            is_required=True,
            type="PlainText",
            display_name="Title",
            help_text="The title of the blog post",
        ),
        StaticField(
            is_required=True,
            type="RichText",
            display_name="Content",
            help_text="The content of the blog post",
        ),
        StaticField(
            is_required=True,
            type=,
            display_name="Author",
            help_text="The author of the blog post",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `str` — Name of the collection. Each collection name must be distinct.
    
</dd>
</dl>

<dl>
<dd>

**singular_name:** `str` — Singular name of each item.
    
</dd>
</dl>

<dl>
<dd>

**slug:** `typing.Optional[str]` — Part of a URL that identifier
    
</dd>
</dl>

<dl>
<dd>

**fields:** `typing.Optional[typing.List[FieldCreate]]` — An array of custom fields to add to the collection
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="src/webflow/collections/client.py">get</a>(...) -> Collection</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the full details of a collection from its ID.

Required scope | `cms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.get(
    collection_id="580e63fc8c9a982ac9b8b745",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="src/webflow/collections/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a collection using its ID.

Required scope | `cms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.delete(
    collection_id="580e63fc8c9a982ac9b8b745",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.<a href="src/webflow/collections/client.py">patch</a>(...) -> Collection</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a collection's display name, singular name, slug, or field groups.

**Field group rules:**
- A collection can have a maximum of 50 field groups
- Each `displayName` must be unique across all field groups in the collection
- Each `fieldId` must be unique across all field groups in the collection
- Ecommerce collections do not support field groups

Required scope | `cms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.patch(
    collection_id="580e63fc8c9a982ac9b8b745",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `typing.Optional[str]` — Name given to the Collection
    
</dd>
</dl>

<dl>
<dd>

**singular_name:** `typing.Optional[str]` — The name of one Item in Collection (e.g. ”Blog Post” if the Collection is called “Blog Posts”)
    
</dd>
</dl>

<dl>
<dd>

**slug:** `typing.Optional[str]` — Slug of Collection in Site URL structure
    
</dd>
</dl>

<dl>
<dd>

**field_groups:** `typing.Optional[typing.List[FieldGroup]]` — The list of field groups in the Collection. Replaces the existing field groups.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Pages
<details><summary><code>client.pages.<a href="src/webflow/pages/client.py">list</a>(...) -> PageList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List of all pages for a site.

<Note>
  This endpoint supports:

  - `filter[title][contains]` queries: case-insensitive, literal substring matching on the page title, with a 1–256 character value. For example, `filter[title][contains]=about`.
</Note>

Required scope | `pages:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.pages.list(
    site_id="580e63e98c9a982ac9b8b741",
    locale_id="65427cf400e02b306eaa04a0",
    limit=1,
    offset=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[PagesListRequestFilter]` 

Filter pages by title using bracket notation: `filter[title][contains]=<value>`.

Example: `filter[title][contains]=about`.

`contains` is case-insensitive and matches literal substrings; regular expressions and wildcards are not supported. The value must be 1–256 characters. When `localeId` is provided, the match uses that locale's title, falling back to the page's default title when the locale has no localized title.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pages.<a href="src/webflow/pages/client.py">get_metadata</a>(...) -> Page</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get metadata information for a single page.

Required scope | `pages:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.pages.get_metadata(
    page_id="63c720f9347c2139b248e552",
    locale_id="65427cf400e02b306eaa04a0",
    translatable="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page_id:** `str` — Unique identifier for a Page
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**translatable:** `typing.Optional[str]` 

Unique identifier for the secondary Locale you're translating **into**. Returns only content that hasn't been excluded from translation for that locale.

This is independent of `localeId`, which selects which version of the content is returned. To fetch the source text to translate, request the primary locale's content and set `translatable` to the locale you're translating into:

`?localeId={primary locale id}&translatable={target locale id}`

Only exclusion rules scoped to manual translation are respected — rules scoped only to automatic translation don't affect this parameter's response.

Omitting `translatable` returns the same response as if this parameter didn't exist. The value must be the id of one of the site's secondary locales — the primary locale id, or any other value, returns a `400` error. Requires translation exclusions to be enabled for the site; if they aren't, the request returns a `403` error.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pages.<a href="src/webflow/pages/client.py">update_page_settings</a>(...) -> Page</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update Page-level metadata, including SEO and Open Graph fields.

Required scope | `pages:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.pages import PageMetadataWriteSeo, PageMetadataWriteOpenGraph

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.pages.update_page_settings(
    page_id="63c720f9347c2139b248e552",
    locale_id="65427cf400e02b306eaa04a0",
    title="Guide to the Galaxy",
    slug="guide-to-the-galaxy",
    seo=PageMetadataWriteSeo(
        title="The Ultimate Hitchhiker\'s Guide to the Galaxy",
        description="Everything you need to know about the galaxy, from avoiding Vogon poetry to the importance of towels.",
    ),
    open_graph=PageMetadataWriteOpenGraph(
        title="Explore the Cosmos with The Ultimate Guide",
        title_copied=False,
        description="Dive deep into the mysteries of the universe with your guide to everything galactic.",
        description_copied=False,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page_id:** `str` — Unique identifier for a Page
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**title:** `typing.Optional[str]` — Title for the page
    
</dd>
</dl>

<dl>
<dd>

**slug:** `typing.Optional[str]` 

Slug for the page.

**Note:** The slug field is ignored in the following cases — all other fields in the same request still apply:
- The site's home page, collection template pages, and utility pages (e.g. 404, password, search).
- For secondary locales, updating the slug requires an <a href="https://webflow.com/feature/localization">Advanced or Enterprise localization add-on plan</a>.
    
</dd>
</dl>

<dl>
<dd>

**seo:** `typing.Optional[PageMetadataWriteSeo]` — SEO-related fields for the Page
    
</dd>
</dl>

<dl>
<dd>

**open_graph:** `typing.Optional[PageMetadataWriteOpenGraph]` — Open Graph fields for the Page
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pages.<a href="src/webflow/pages/client.py">get_content</a>(...) -> Dom</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get text and component instance content from a static page.

<Badge intent="info">Localization</Badge>

Required scope | `pages:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.pages.get_content(
    page_id="63c720f9347c2139b248e552",
    locale_id="65427cf400e02b306eaa04a0",
    limit=1,
    offset=1,
    translatable="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page_id:** `str` — Unique identifier for a Page
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**translatable:** `typing.Optional[str]` 

Unique identifier for the secondary Locale you're translating **into**. Returns only content that hasn't been excluded from translation for that locale.

This is independent of `localeId`, which selects which version of the content is returned. To fetch the source text to translate, request the primary locale's content and set `translatable` to the locale you're translating into:

`?localeId={primary locale id}&translatable={target locale id}`

Only exclusion rules scoped to manual translation are respected — rules scoped only to automatic translation don't affect this parameter's response.

Omitting `translatable` returns the same response as if this parameter didn't exist. The value must be the id of one of the site's secondary locales — the primary locale id, or any other value, returns a `400` error. Requires translation exclusions to be enabled for the site; if they aren't, the request returns a `403` error.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pages.<a href="src/webflow/pages/client.py">update_static_content</a>(...) -> UpdateStaticContentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint updates content on a static page in **secondary locales**. It supports updating up to 1000 nodes in a single request.

Before making updates:
1. Use the [get page content](/data/reference/pages-and-components/pages/get-content) endpoint to identify available content nodes and their types.
2. If the page has component instances, retrieve the component's properties that you'll override using the [get component properties](/data/reference/pages-and-components/components/get-properties) endpoint.
3. DOM elements may include a `data-w-id` attribute. This attribute is used by Webflow to maintain custom attributes and links across locales. Always include the original `data-w-id` value in your update requests to ensure consistent behavior across all locales.

<Note>
  This endpoint is specifically for localized pages. Ensure that the specified `localeId` is a valid **secondary locale** for the site otherwise the request will fail.
</Note>

Required scope | `pages:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, TextNodeWrite
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.pages.update_static_content(
    page_id="63c720f9347c2139b248e552",
    locale_id="localeId",
    nodes=[
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad623",
            text="<h1>The Hitchhiker\'s Guide to the Galaxy</h1>",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad627",
            text="<div><h3>Don\'t Panic!</h3><p>Always know where your towel is.</p></div>",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad635",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad642",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad671",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad629",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page_id:** `str` — Unique identifier for a Page
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `str` — The locale identifier.
    
</dd>
</dl>

<dl>
<dd>

**nodes:** `typing.List[PageDomWriteNodesItem]` — List of DOM Nodes with the new content that will be updated in each node.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Components
<details><summary><code>client.components.<a href="src/webflow/components/client.py">list</a>(...) -> ComponentList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List of all components for a site.

Required scope | `components:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.components.list(
    site_id="580e63e98c9a982ac9b8b741",
    branch_id="68026fa68ef6dc744c75b833",
    limit=1,
    offset=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**branch_id:** `typing.Optional[str]` — Scope the operation to work on a specific branch.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.components.<a href="src/webflow/components/client.py">get_content</a>(...) -> ComponentDom</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get static content from a component definition. This includes text nodes, image nodes, select nodes, text input nodes, submit button nodes, and nested component instances.
To retrieve dynamic content set by component properties, use the [get component properties](/data/reference/pages-and-components/components/get-properties) endpoint.

<Note>If you do not provide a Locale ID in your request, the response will return any content that can be localized from the Primary locale.</Note>

Required scope | `components:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.components.get_content(
    site_id="580e63e98c9a982ac9b8b741",
    component_id="8505ba55-ef72-629e-f85c-33e4b703d48b",
    locale_id="65427cf400e02b306eaa04a0",
    branch_id="68026fa68ef6dc744c75b833",
    limit=1,
    offset=1,
    translatable="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**component_id:** `str` — Unique identifier for a Component
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**branch_id:** `typing.Optional[str]` — Scope the operation to work on a specific branch.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**translatable:** `typing.Optional[str]` 

Unique identifier for the secondary Locale you're translating **into**. Returns only content that hasn't been excluded from translation for that locale.

This is independent of `localeId`, which selects which version of the content is returned. To fetch the source text to translate, request the primary locale's content and set `translatable` to the locale you're translating into:

`?localeId={primary locale id}&translatable={target locale id}`

Only exclusion rules scoped to manual translation are respected — rules scoped only to automatic translation don't affect this parameter's response.

Omitting `translatable` returns the same response as if this parameter didn't exist. The value must be the id of one of the site's secondary locales — the primary locale id, or any other value, returns a `400` error. Requires translation exclusions to be enabled for the site; if they aren't, the request returns a `403` error.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.components.<a href="src/webflow/components/client.py">update_content</a>(...) -> ComponentsUpdateContentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint updates content within a component defintion for **secondary locales**. It supports updating up to 1000 nodes in a single request.

Before making updates:
1. Use the [get component content](/data/reference/pages-and-components/components/get-content) endpoint to identify available content nodes and their types.
2. If your component definition has a component instance nested within it, retrieve the nested component instance's properties that you'll override using the [get component properties](/data/reference/pages-and-components/components/get-properties) endpoint.
3. DOM elements may include a `data-w-id` attribute. This attribute is used by Webflow to maintain custom attributes and links across locales. Always include the original `data-w-id` value in your update requests to ensure consistent behavior across all locales.

<Note>
  This endpoint is specifically for localizing component definitions. Ensure that the specified `localeId` is a valid **secondary locale** for the site otherwise the request will fail.
</Note>

Required scope | `components:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, TextNodeWrite
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.components.update_content(
    site_id="580e63e98c9a982ac9b8b741",
    component_id="8505ba55-ef72-629e-f85c-33e4b703d48b",
    locale_id="65427cf400e02b306eaa04a0",
    branch_id="68026fa68ef6dc744c75b833",
    nodes=[
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad623",
            text="<h1>The Hitchhiker\'s Guide to the Galaxy</h1>",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad627",
            text="<div><h3>Don\'t Panic!</h3><p>Always know where your towel is.</p></div>",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad635",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad642",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad671",
        ),
        TextNodeWrite(
            node_id="a245c12d-995b-55ee-5ec7-aa36a6cad629",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**component_id:** `str` — Unique identifier for a Component
    
</dd>
</dl>

<dl>
<dd>

**nodes:** `typing.List[ComponentDomWriteNodesItem]` — List of DOM Nodes with the new content that will be updated in each node.
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**branch_id:** `typing.Optional[str]` — Scope the operation to work on a specific branch.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.components.<a href="src/webflow/components/client.py">get_properties</a>(...) -> ComponentProperties</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the default property values of a component definition.

<Note>If you do not include a `localeId` in your request, the response will return any properties that can be localized from the Primary locale.</Note>

Required scope | `components:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.components.get_properties(
    site_id="580e63e98c9a982ac9b8b741",
    component_id="8505ba55-ef72-629e-f85c-33e4b703d48b",
    locale_id="65427cf400e02b306eaa04a0",
    branch_id="68026fa68ef6dc744c75b833",
    limit=1,
    offset=1,
    translatable="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**component_id:** `str` — Unique identifier for a Component
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**branch_id:** `typing.Optional[str]` — Scope the operation to work on a specific branch.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**translatable:** `typing.Optional[str]` 

Unique identifier for the secondary Locale you're translating **into**. Returns only content that hasn't been excluded from translation for that locale.

This is independent of `localeId`, which selects which version of the content is returned. To fetch the source text to translate, request the primary locale's content and set `translatable` to the locale you're translating into:

`?localeId={primary locale id}&translatable={target locale id}`

Only exclusion rules scoped to manual translation are respected — rules scoped only to automatic translation don't affect this parameter's response.

Omitting `translatable` returns the same response as if this parameter didn't exist. The value must be the id of one of the site's secondary locales — the primary locale id, or any other value, returns a `400` error. Requires translation exclusions to be enabled for the site; if they aren't, the request returns a `403` error.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.components.<a href="src/webflow/components/client.py">update_properties</a>(...) -> ComponentsUpdatePropertiesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the default property values of a component definition in a specificed locale.

Before making updates:
1. Use the [get component properties](/data/reference/pages-and-components/components/get-properties) endpoint to identify properties that can be updated in a secondary locale.
2. Rich Text properties may include a `data-w-id` attribute. This attribute is used by Webflow to maintain links across locales. Always include the original `data-w-id` value in your update requests to ensure consistent behavior across all locales.

<Note>The request requires a secondary locale ID. If a `localeId` is missing, the request will not be processed and will result in an error.</Note>

Required scope | `components:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.components import ComponentPropertiesWritePropertiesItem

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.components.update_properties(
    site_id="580e63e98c9a982ac9b8b741",
    component_id="8505ba55-ef72-629e-f85c-33e4b703d48b",
    locale_id="65427cf400e02b306eaa04a0",
    branch_id="68026fa68ef6dc744c75b833",
    properties=[
        ComponentPropertiesWritePropertiesItem(
            property_id="a245c12d-995b-55ee-5ec7-aa36a6cad623",
            text="The Hitchhiker’s Guide to the Galaxy",
        ),
        ComponentPropertiesWritePropertiesItem(
            property_id="a245c12d-995b-55ee-5ec7-aa36a6cad627",
            text="<div><h3>Dont Panic!</h3><p>Always know where your towel is.</p></div>",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**component_id:** `str` — Unique identifier for a Component
    
</dd>
</dl>

<dl>
<dd>

**properties:** `typing.List[ComponentPropertiesWritePropertiesItem]` — A list of component properties to update within the specified secondary locale.
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**branch_id:** `typing.Optional[str]` — Scope the operation to work on a specific branch.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Libraries
<details><summary><code>client.libraries.<a href="src/webflow/libraries/client.py">update</a>(...) -> Library</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Unshare a library, share an unshared library again, or turn automatic installs on or off. This endpoint works on any library of the token's workspace, code libraries included. Pass the `profileId` from [List Libraries](/data/reference/libraries/list) as `profile_id`.

This endpoint is synchronous. It returns the updated library at its latest version.

`shared` requires permission to manage libraries in the workspace for a code library, or on the site that shares any other library. `autoInstall` requires permission to manage libraries in the workspace.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.libraries.update(
    profile_id="6a1f0c2e8b3d4a5f6e7d8c00",
    auto_install=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**profile_id:** `str` — Unique identifier for a library across all its versions (the `profileId` from List Libraries)
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdateLibrarySettingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.libraries.<a href="src/webflow/libraries/client.py">push</a>(...) -> LibraryPushAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the sites that installed a library to its latest version. This endpoint works on any shared library of the token's workspace, code libraries included. Pass the `profileId` from [List Libraries](/data/reference/libraries/list) as `profile_id`.

By default, the push updates every outdated site. Each update replaces the library's components on that site. The `siteIds` in the response are the sites the push updates. The push runs in the background. Poll [Get Library Push Status](/data/reference/libraries/get-code-library-push-status) until `status` is `finished`.

Requires permission to manage libraries in the workspace. For a library a site shares, permission to manage libraries on that site is also enough.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.libraries.push(
    profile_id="6a1f0c2e8b3d4a5f6e7d8c00",
    site_ids=[
        "6a1f0c2e8b3d4a5f6e7d8c11"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**profile_id:** `str` — Unique identifier for a library across all its versions (the `profileId` from List Libraries)
    
</dd>
</dl>

<dl>
<dd>

**request:** `PushLibraryUpdatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.libraries.<a href="src/webflow/libraries/client.py">get_push_status</a>(...) -> LibraryPushStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get whether pushed updates of a library are still running. This endpoint works on any shared library of the token's workspace, code libraries included. The status is `pending` while any site that installed the library has a library task running, and `finished` when none has. `pendingSiteIds` lists the sites still updating.

This status has no `failed` value. Returns 404 when the library isn't found or isn't shared.

Requires permission to manage libraries in the workspace. For a library a site shares, permission to manage libraries on that site is also enough.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.libraries.get_push_status(
    profile_id="6a1f0c2e8b3d4a5f6e7d8c00",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**profile_id:** `str` — Unique identifier for a library across all its versions (the `profileId` from List Libraries)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scripts
<details><summary><code>client.scripts.<a href="src/webflow/scripts/client.py">list</a>(...) -> RegisteredScriptList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a list of scripts that have been registered to a site. A site can have a maximum of 800 registered scripts.

<Note title="Script Registration">
  To apply a script to a site or page, the script must first be registered to a site via the [Register Script](/data/reference/custom-code/custom-code/register-hosted) endpoints. Once registered, the script can be applied to a Site or Page using the appropriate endpoints. See the documentation on [working with Custom Code](/data/docs/custom-code) for more information.
</Note>

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.scripts.list(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="src/webflow/scripts/client.py">register_hosted</a>(...) -> CustomCodeHostedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register a hosted script to a site.

<Note title="Script Registration">
  To apply a script to a site or page, the script must first be registered to a site via the [Register Script](/data/reference/custom-code/custom-code/register-hosted) endpoints. Once registered, the script can be applied to a Site or Page using the appropriate endpoints. See the documentation on [working with Custom Code](/data/docs/custom-code) for more information.
</Note>

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.scripts.register_hosted(
    site_id="580e63e98c9a982ac9b8b741",
    hosted_location="hostedLocation",
    integrity_hash="integrityHash",
    version="version",
    display_name="displayName",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**hosted_location:** `str` — URI for an externally hosted script location
    
</dd>
</dl>

<dl>
<dd>

**integrity_hash:** `str` — Sub-Resource Integrity Hash
    
</dd>
</dl>

<dl>
<dd>

**version:** `str` — A Semantic Version (SemVer) string, denoting the version of the script
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `str` — User-facing name for the script. Must be between 1 and 50 alphanumeric characters
    
</dd>
</dl>

<dl>
<dd>

**can_copy:** `typing.Optional[bool]` — Define whether the script can be copied on site duplication and transfer
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="src/webflow/scripts/client.py">register_inline</a>(...) -> CustomCodeInlineResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register an inline script to a site. Inline scripts are limited to 2000 characters.

<Note title="Script Registration">
  To apply a script to a site or page, the script must first be registered to a site via the [Register Script](/data/reference/custom-code/custom-code/register-hosted) endpoints. Once registered, the script can be applied to a Site or Page using the appropriate endpoints. See the documentation on [working with Custom Code](/data/docs/custom-code) for more information.
</Note>

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.scripts.register_inline(
    site_id="580e63e98c9a982ac9b8b741",
    source_code="alert(\'hello world\');",
    version="0.0.1",
    display_name="Alert",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**source_code:** `str` — The code to be added to the site (to be hosted by Webflow).
    
</dd>
</dl>

<dl>
<dd>

**version:** `str` — A Semantic Version (SemVer) string, denoting the version of the script
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `str` — User-facing name for the script. Must be between 1 and 50 alphanumeric characters
    
</dd>
</dl>

<dl>
<dd>

**integrity_hash:** `typing.Optional[str]` — Sub-Resource Integrity Hash. Only required for externally hosted scripts (passed via hostedLocation)
    
</dd>
</dl>

<dl>
<dd>

**can_copy:** `typing.Optional[bool]` — Define whether the script can be copied on site duplication and transfer
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Assets
<details><summary><code>client.assets.<a href="src/webflow/assets/client.py">list</a>(...) -> Assets</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List of assets uploaded to a site

Required scope | `assets:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.assets.list(
    site_id="580e63e98c9a982ac9b8b741",
    locale_id="65427cf400e02b306eaa04a0",
    offset=1,
    limit=1,
    folder_id="folderId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**folder_id:** `typing.Optional[str]` 

Filter assets to those in the specified folder and all descendant folders.
Must be a 24-character hex ObjectId.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/webflow/assets/client.py">create</a>(...) -> AssetUpload</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The first step in uploading an asset to a site.


This endpoint generates a response with the following information: `uploadUrl` and `uploadDetails`.


Use these properties in the header of a [POST request to Amazson s3](https://docs.aws.amazon.com/AmazonS3/latest/API/RESTObjectPOST.html) to complete the upload.


To learn more about how to upload assets to Webflow, see our [assets guide](/data/docs/working-with-assets).

 Required scope | `assets:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.assets.create(
    site_id="580e63e98c9a982ac9b8b741",
    file_name="file.png",
    file_hash="3c7d87c9575702bc3b1e991f4d3c638e",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**file_name:** `str` — File name including file extension. File names must be less than 100 characters.
    
</dd>
</dl>

<dl>
<dd>

**file_hash:** `str` — MD5 hash of the file
    
</dd>
</dl>

<dl>
<dd>

**parent_folder:** `typing.Optional[str]` — ID of the Asset folder (optional)
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — Size of the file in bytes. Maximum 30 MB.
    
</dd>
</dl>

<dl>
<dd>

**width:** `typing.Optional[int]` — Intrinsic width of the image in pixels. Webflow stores this value as provided. Omit for non-image files.
    
</dd>
</dl>

<dl>
<dd>

**height:** `typing.Optional[int]` — Intrinsic height of the image in pixels. Webflow stores this value as provided. Omit for non-image files.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/webflow/assets/client.py">get</a>(...) -> Asset</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get details about an asset

Required scope | `assets:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.assets.get(
    asset_id="580e63fc8c9a982ac9b8b745",
    locale_id="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**asset_id:** `str` — Unique identifier for an Asset on a site
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/webflow/assets/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an Asset

Required Scope: `assets: write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.assets.delete(
    asset_id="580e63fc8c9a982ac9b8b745",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**asset_id:** `str` — Unique identifier for an Asset on a site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/webflow/assets/client.py">update</a>(...) -> Asset</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update details of an Asset.

Required scope | `assets:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.assets.update(
    asset_id="580e63fc8c9a982ac9b8b745",
    locale_id="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**asset_id:** `str` — Unique identifier for an Asset on a site
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `typing.Optional[str]` — A human readable name for the asset. This value is not localizable.
    
</dd>
</dl>

<dl>
<dd>

**alt_text:** `typing.Optional[str]` — Alternate text describing the image
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/webflow/assets/client.py">list_folders</a>(...) -> AssetFolderList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List Asset Folders within a given site

Required scope | `assets:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.assets.list_folders(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/webflow/assets/client.py">create_folder</a>(...) -> AssetFolder</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create an Asset Folder within a given site

Required scope | `assets:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.assets.create_folder(
    site_id="580e63e98c9a982ac9b8b741",
    display_name="my asset folder",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `str` — A human readable name for the Asset Folder
    
</dd>
</dl>

<dl>
<dd>

**parent_folder:** `typing.Optional[str]` — An (optional) pointer to a parent Asset Folder (or null for root)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/webflow/assets/client.py">get_folder</a>(...) -> AssetFolder</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get details about a specific Asset Folder

Required scope | `assets:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.assets.get_folder(
    asset_folder_id="6390c49774a71f0e3c1a08ee",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**asset_folder_id:** `str` — Unique identifier for an Asset Folder
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Custom Fonts
<details><summary><code>client.custom_fonts.<a href="src/webflow/custom_fonts/client.py">list</a>(...) -> CustomFonts</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the custom fonts uploaded to a site.

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.custom_fonts.list(
    site_id="580e63e98c9a982ac9b8b741",
    offset=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.custom_fonts.<a href="src/webflow/custom_fonts/client.py">create</a>(...) -> CustomFontCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register a custom font on a site and get a presigned S3 URL to upload the font binary.

The response includes a `customFont` object and an `upload` object. Use the `upload.url` and `upload.fields`
to POST the font binary directly to S3 as `multipart/form-data`. The binary must go in a field named `file`
and must be the last field in the form (an AWS S3 requirement). S3 returns `201 Created` on a successful upload.

To learn more, see [Custom fonts](/data/docs/custom-fonts).

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.custom_fonts.create(
    site_id="580e63e98c9a982ac9b8b741",
    file_name="AcmeSans-Regular.woff2",
    file_hash="3c7d87c9575702bc3b1e991f4d3c638e",
    font_family="Acme Sans",
    weight=400,
    italic=False,
    font_display="auto",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**file_name:** `str` — File name including extension. Accepted extensions are `.woff2`, `.woff`, `.ttf`, `.otf`, and `.eot`. Maximum 256 characters.
    
</dd>
</dl>

<dl>
<dd>

**file_hash:** `str` — Lowercase hex MD5 hash of the font binary (exactly 32 characters)
    
</dd>
</dl>

<dl>
<dd>

**font_family:** `str` — The CSS font-family name (1-256 characters). Commas are stripped server-side.
    
</dd>
</dl>

<dl>
<dd>

**weight:** `int` — CSS font-weight value (1-1000)
    
</dd>
</dl>

<dl>
<dd>

**italic:** `bool` — Whether the font is italic
    
</dd>
</dl>

<dl>
<dd>

**font_display:** `CustomFontsCreateRequestFontDisplay` — CSS font-display value
    
</dd>
</dl>

<dl>
<dd>

**axes:** `typing.Optional[typing.List[CustomFontAxis]]` — Variable font axes. Omit or pass an empty array for static fonts.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.custom_fonts.<a href="src/webflow/custom_fonts/client.py">get</a>(...) -> CustomFontsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get details about a custom font on a site.

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.custom_fonts.get(
    site_id="580e63e98c9a982ac9b8b741",
    font_id="66f3a1b2c4d5e6f7a8b9c0d1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**font_id:** `str` — Unique identifier for a custom font on a site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.custom_fonts.<a href="src/webflow/custom_fonts/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a custom font from a site.

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.custom_fonts.delete(
    site_id="580e63e98c9a982ac9b8b741",
    font_id="66f3a1b2c4d5e6f7a8b9c0d1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**font_id:** `str` — Unique identifier for a custom font on a site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.custom_fonts.<a href="src/webflow/custom_fonts/client.py">update</a>(...) -> CustomFontsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the metadata of a custom font. The font binary is not changed by this endpoint.
To replace the binary, use [Replace custom font file](#operation/replace-custom-font-file).

The request body must include at least one of `fontFamily`, `weight`, `italic`, or `fontDisplay`.

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.custom_fonts.update(
    site_id="580e63e98c9a982ac9b8b741",
    font_id="66f3a1b2c4d5e6f7a8b9c0d1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**font_id:** `str` — Unique identifier for a custom font on a site
    
</dd>
</dl>

<dl>
<dd>

**font_family:** `typing.Optional[str]` — The CSS font-family name (1-256 characters)
    
</dd>
</dl>

<dl>
<dd>

**weight:** `typing.Optional[int]` — CSS font-weight value (1-1000)
    
</dd>
</dl>

<dl>
<dd>

**italic:** `typing.Optional[bool]` — Whether the font is italic
    
</dd>
</dl>

<dl>
<dd>

**font_display:** `typing.Optional[CustomFontsUpdateRequestFontDisplay]` — CSS font-display value
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.custom_fonts.<a href="src/webflow/custom_fonts/client.py">replace_file</a>(...) -> CustomFontCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace the binary of an existing custom font while preserving its ID and any references to it.
The upload handshake is identical to [Create custom font](#operation/create-custom-font).

If the existing font has a non-empty `axes` array (a variable font), you must include an `axes` field
in the request. Send `axes: []` to declare that the new binary is a static font, or send the new variable
axes to declare it is still variable. Omitting `axes` when the existing font is variable returns `400`.

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.custom_fonts.replace_file(
    site_id="580e63e98c9a982ac9b8b741",
    font_id="66f3a1b2c4d5e6f7a8b9c0d1",
    file_name="AcmeSans-Regular-v2.woff2",
    file_hash="3c7d87c9575702bc3b1e991f4d3c638e",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**font_id:** `str` — Unique identifier for a custom font on a site
    
</dd>
</dl>

<dl>
<dd>

**file_name:** `str` — File name including extension. Accepted extensions are `.woff2`, `.woff`, `.ttf`, `.otf`, and `.eot`. Maximum 256 characters.
    
</dd>
</dl>

<dl>
<dd>

**file_hash:** `str` — Lowercase hex MD5 hash of the font binary (exactly 32 characters)
    
</dd>
</dl>

<dl>
<dd>

**axes:** `typing.Optional[typing.List[CustomFontAxis]]` — Variable font axes for the replacement binary. Required when the existing font has a non-empty `axes` array.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.custom_fonts.<a href="src/webflow/custom_fonts/client.py">batch_create</a>(...) -> CustomFontBatchCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register 1–25 custom fonts in a single request and get a presigned S3 URL for each one.
This collapses the registration step for a whole font family (for example, Regular, Bold,
Italic, and Bold Italic) into one rate-limited request.

Registration is batched, but the binary uploads are not: the response contains one `upload`
object per registered font, and you must POST each font binary to its own presigned S3 URL
exactly as you would for [Create custom font](#operation/create-custom-font). The Webflow API
server never receives the raw font bytes.

The response is `200 OK` for a valid request body. Per-font results are reported in the
`created` and `failed` arrays. If the site's font limit is reached partway through the batch,
the fonts that still fit are registered and returned in `created`, while the rest appear in
`failed` with `name: "FontLimitReached"` — valid fonts are never discarded because a later
font in the same batch could not be registered. Each presigned URL expires approximately
15 minutes after issuance, so upload the binaries promptly.

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.custom_fonts import CustomFontBatchCreateRequestItemsItem

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.custom_fonts.batch_create(
    site_id="580e63e98c9a982ac9b8b741",
    items=[
        CustomFontBatchCreateRequestItemsItem(
            file_name="AcmeSans-Regular.woff2",
            file_hash="3c7d87c9575702bc3b1e991f4d3c638e",
            font_family="Acme Sans",
            weight=400,
            italic=False,
            font_display="auto",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[CustomFontBatchCreateRequestItemsItem]` — The custom fonts to register. Each item uses the same shape as the single-font create request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.custom_fonts.<a href="src/webflow/custom_fonts/client.py">batch_delete</a>(...) -> CustomFontBatchDeleteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete 1-100 custom fonts in a single request. The response is always `200 OK` for a valid request body.
Per-font results are reported in the `deleted` and `failed` arrays.

The endpoint is idempotent: fonts that do not exist appear in `failed` with `name: "NotFound"` rather than
failing the entire request. You can safely retry a partial failure by re-sending only the IDs that did not
appear in `deleted`.

Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.custom_fonts import CustomFontBatchDeleteRequestItemsItem

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.custom_fonts.batch_delete(
    site_id="580e63e98c9a982ac9b8b741",
    items=[
        CustomFontBatchDeleteRequestItemsItem(
            id="66f3a1b2c4d5e6f7a8b9c0d1",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[CustomFontBatchDeleteRequestItemsItem]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Webhooks
<details><summary><code>client.webhooks.<a href="src/webflow/webhooks/client.py">list</a>(...) -> WebhookList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all App-created Webhooks registered for a given site

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.webhooks.list(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/webflow/webhooks/client.py">create</a>(...) -> Webhook</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new Webhook.

Limit of 75 registrations per `triggerType`, per site.

<Note>Access to this endpoint requires a bearer token from a [Data Client App](/data/docs/data-clients/getting-started).</Note>
Required scope | `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.webhooks.create(
    site_id_="580e63e98c9a982ac9b8b741",
    id="582266e0cd48de0f0e3c6d8b",
    trigger_type="form_submission",
    url="https://webhook.site/7f7f7f7f-7f7f-7f7f-7f7f-7f7f7f7f7f7f",
    workspace_id="4f4e46fd476ea8c507000001",
    site_id="562ac0395358780a1f5e6fbd",
    last_triggered=datetime.datetime.fromisoformat("2023-02-08T23:59:28+00:00"),
    created_on=datetime.datetime.fromisoformat("2022-11-08T23:59:28+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `Webhook` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/webflow/webhooks/client.py">get</a>(...) -> Webhook</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a specific Webhook instance

Required scope: `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.webhooks.get(
    webhook_id="580e64008c9a982ac9b8b754",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**webhook_id:** `str` — Unique identifier for a Webhook
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/webflow/webhooks/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a Webhook

Required scope: `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.webhooks.delete(
    webhook_id="580e64008c9a982ac9b8b754",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**webhook_id:** `str` — Unique identifier for a Webhook
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Forms
<details><summary><code>client.forms.<a href="src/webflow/forms/client.py">list</a>(...) -> FormList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List forms for a given site.

Required scope | `forms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.forms.list(
    site_id="580e63e98c9a982ac9b8b741",
    limit=1,
    offset=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.forms.<a href="src/webflow/forms/client.py">get</a>(...) -> Form</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get information about a given form.

Required scope | `forms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.forms.get(
    form_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**form_id:** `str` — Unique identifier for a Form
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.forms.<a href="src/webflow/forms/client.py">list_submissions</a>(...) -> FormSubmissionList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List form submissions for a given form

<Note title="Forms in components">
  When a form is used in a component definition, each instance of the form is considered a unique form.

  To get a combined list of submissions for a form that appears across multiple component instances, use the [List Form Submissions by Site](/data/reference/forms/form-submissions/list-submissions-by-site) endpoint.
</Note>

Required scope | `forms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.forms.list_submissions(
    form_id="580e63e98c9a982ac9b8b741",
    offset=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**form_id:** `str` — Unique identifier for a Form
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.forms.<a href="src/webflow/forms/client.py">get_submission</a>(...) -> FormSubmission</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get information about a given form submissio.

Required scope | `forms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.forms.get_submission(
    form_submission_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**form_submission_id:** `str` — Unique identifier for a Form Submission
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.forms.<a href="src/webflow/forms/client.py">delete_submission</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a form submission


Required scope | `forms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.forms.delete_submission(
    form_submission_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**form_submission_id:** `str` — Unique identifier for a Form Submission
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.forms.<a href="src/webflow/forms/client.py">update_submission</a>(...) -> FormSubmission</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update hidden fields on a form submission

Required scope | `forms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.forms.update_submission(
    form_submission_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**form_submission_id:** `str` — Unique identifier for a Form Submission
    
</dd>
</dl>

<dl>
<dd>

**form_submission_data:** `typing.Optional[typing.Dict[str, typing.Any]]` — An existing **hidden field** defined on the form schema, and the corresponding value to set
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Products
<details><summary><code>client.products.<a href="src/webflow/products/client.py">list</a>(...) -> ProductAndSkUsList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve all products for a site.

Use `limit` and `offset` to page through all products with subsequent requests. All SKUs for each product
will also be fetched and returned. The `limit`, `offset` and `total` values represent Products only and do not include any SKUs.

Required scope | `ecommerce:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.products.list(
    site_id="580e63e98c9a982ac9b8b741",
    offset=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/webflow/products/client.py">create</a>(...) -> ProductAndSkUs</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new ecommerce product and defaultSKU. A product, at minimum, must have a single SKU.

To create a product with multiple SKUs:
  - First, create a list of `sku-properties`, also known as [product options](https://help.webflow.com/hc/en-us/articles/33961334531347-Create-product-options-and-variants). For example, a T-shirt product may have a "color" `sku-property`, with a list of enum values: red, yellow, and blue, another `sku-property` may be "size", with a list of enum values: small, medium, and large.
  - Once, a product is created with a list of `sku-properties`, Webflow will create a **default SKU**, which is always a combination of the first `enum` values of each `sku-property`. (e.g. Small - Red - T-Shirt)
  - After creation, you can create additional SKUs for the product, using the [Create SKUs endpoint.](/data/reference/ecommerce/products/create-sku)

Upon creation, the default product type will be `Advanced`, which ensures all Product and SKU fields will be shown to users in the Designer.

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, ProductFieldData, SkuPropertyList, SkuPropertyListEnumItem, SkuFieldData, SkuFieldDataPrice
from webflow.environment import WebflowEnvironment
from webflow.products import ProductSkuCreateProduct, ProductSkuCreateSku

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.products.create(
    site_id="580e63e98c9a982ac9b8b741",
    publish_status="staging",
    product=ProductSkuCreateProduct(
        field_data=ProductFieldData(
            name="Colorful T-shirt",
            slug="colorful-t-shirt",
            description="Our best-selling t-shirt available in multiple colors and sizes",
            sku_properties=[
                SkuPropertyList(
                    id="color",
                    name="Color",
                    enum=[
                        SkuPropertyListEnumItem(
                            id="red",
                            name="Red",
                            slug="red",
                        ),
                        SkuPropertyListEnumItem(
                            id="yellow",
                            name="Yellow",
                            slug="yellow",
                        ),
                        SkuPropertyListEnumItem(
                            id="blue",
                            name="Blue",
                            slug="blue",
                        )
                    ],
                ),
                SkuPropertyList(
                    id="size",
                    name="Size",
                    enum=[
                        SkuPropertyListEnumItem(
                            id="small",
                            name="Small",
                            slug="small",
                        ),
                        SkuPropertyListEnumItem(
                            id="medium",
                            name="Medium",
                            slug="medium",
                        ),
                        SkuPropertyListEnumItem(
                            id="large",
                            name="Large",
                            slug="large",
                        )
                    ],
                )
            ],
        ),
    ),
    sku=ProductSkuCreateSku(
        field_data=SkuFieldData(
            name="Colorful T-shirt - Red Small",
            slug="colorful-t-shirt-red-small",
            price=SkuFieldDataPrice(
                value=2499,
                unit="USD",
                currency="USD",
            ),
            main_image="https://rocketamp-sample-store.myshopify.com/cdn/shop/products/Gildan_2000_Antique_Cherry_Red_Front_1024x1024.jpg?v=1527232987",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**product:** `ProductSkuCreateProduct` 
    
</dd>
</dl>

<dl>
<dd>

**sku:** `ProductSkuCreateSku` 
    
</dd>
</dl>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/webflow/products/client.py">get</a>(...) -> ProductAndSkUs</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single product by its ID. All of its SKUs will also be
retrieved.

Required scope | `ecommerce:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.products.get(
    site_id="580e63e98c9a982ac9b8b741",
    product_id="580e63fc8c9a982ac9b8b745",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**product_id:** `str` — Unique identifier for a Product
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/webflow/products/client.py">update</a>(...) -> Product</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an existing Product.

Updating an existing Product will set the product type to `Advanced`, which ensures all Product and SKU fields will be shown to users in the Designer.

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.products.update(
    site_id="580e63e98c9a982ac9b8b741",
    product_id="580e63fc8c9a982ac9b8b745",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**product_id:** `str` — Unique identifier for a Product
    
</dd>
</dl>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**product:** `typing.Optional[Product]` 
    
</dd>
</dl>

<dl>
<dd>

**sku:** `typing.Optional[Sku]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/webflow/products/client.py">create_sku</a>(...) -> ProductsCreateSkuResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create additional SKUs to manage every [option and variant of your Product.](https://help.webflow.com/hc/en-us/articles/33961334531347-Create-product-options-and-variants)

Creating SKUs through the API will set the product type to `Advanced`, which ensures all Product and SKU fields will be shown to users in the Designer.

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, Sku, SkuFieldData, SkuFieldDataPrice
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.products.create_sku(
    site_id="580e63e98c9a982ac9b8b741",
    product_id="580e63fc8c9a982ac9b8b745",
    skus=[
        Sku(
            id="66072fb71b89448912e2681c",
            cms_locale_id="653ad57de882f528b32e810e",
            last_published=datetime.datetime.fromisoformat("2023-03-17T18:47:35+00:00"),
            last_updated=datetime.datetime.fromisoformat("2023-03-17T18:47:35+00:00"),
            created_on=datetime.datetime.fromisoformat("2023-03-17T18:47:35+00:00"),
            field_data=SkuFieldData(
                name="Colorful T-shirt - Default",
                slug="colorful-t-shirt-default",
                price=SkuFieldDataPrice(
                    value=2499,
                    unit="USD",
                    currency="USD",
                ),
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**product_id:** `str` — Unique identifier for a Product
    
</dd>
</dl>

<dl>
<dd>

**skus:** `typing.List[Sku]` — An array of the SKU data your are adding
    
</dd>
</dl>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/webflow/products/client.py">update_sku</a>(...) -> Sku</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a specified SKU.

Updating an existing SKU will set the Product type to `Advanced`, which ensures all Product and SKU fields will be shown to users in the Designer.

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, Sku, SkuFieldData, SkuFieldDataPrice
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.products.update_sku(
    site_id="580e63e98c9a982ac9b8b741",
    product_id="580e63fc8c9a982ac9b8b745",
    sku_id="5e8518516e147040726cc415",
    sku=Sku(
        id="66072fb71b89448912e2681c",
        cms_locale_id="653ad57de882f528b32e810e",
        last_published=datetime.datetime.fromisoformat("2023-03-17T18:47:35+00:00"),
        last_updated=datetime.datetime.fromisoformat("2023-03-17T18:47:35+00:00"),
        created_on=datetime.datetime.fromisoformat("2023-03-17T18:47:35+00:00"),
        field_data=SkuFieldData(
            name="Colorful T-shirt - Default",
            slug="colorful-t-shirt-default",
            price=SkuFieldDataPrice(
                value=2499,
                unit="USD",
                currency="USD",
            ),
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**product_id:** `str` — Unique identifier for a Product
    
</dd>
</dl>

<dl>
<dd>

**sku_id:** `str` — Unique identifier for a SKU
    
</dd>
</dl>

<dl>
<dd>

**sku:** `Sku` 
    
</dd>
</dl>

<dl>
<dd>

**publish_status:** `typing.Optional[PublishStatus]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Orders
<details><summary><code>client.orders.<a href="src/webflow/orders/client.py">list</a>(...) -> OrderList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all orders created for a given site.

Required scope | `ecommerce:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.orders.list(
    site_id="580e63e98c9a982ac9b8b741",
    status="pending",
    offset=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[OrdersListRequestStatus]` — Filter the orders by status
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/webflow/orders/client.py">get</a>(...) -> Order</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single product by its ID. All of its SKUs will also be
retrieved.

Required scope | `ecommerce:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.orders.get(
    site_id="580e63e98c9a982ac9b8b741",
    order_id="5e8518516e147040726cc415",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `str` — Unique identifier for an Order
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/webflow/orders/client.py">update</a>(...) -> Order</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This API lets you update the fields, `comment`, `shippingProvider`,
and/or `shippingTracking` for a given order. All three fields can be
updated simultaneously or independently.

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.orders.update(
    site_id="580e63e98c9a982ac9b8b741",
    order_id="5e8518516e147040726cc415",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `str` — Unique identifier for an Order
    
</dd>
</dl>

<dl>
<dd>

**comment:** `typing.Optional[str]` — Arbitrary data for your records
    
</dd>
</dl>

<dl>
<dd>

**shipping_provider:** `typing.Optional[str]` — Company or method used to ship order
    
</dd>
</dl>

<dl>
<dd>

**shipping_tracking:** `typing.Optional[str]` — Tracking number for order shipment
    
</dd>
</dl>

<dl>
<dd>

**shipping_tracking_url:** `typing.Optional[str]` — URL to track order shipment
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/webflow/orders/client.py">update_fulfill</a>(...) -> Order</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an order's status to fulfilled

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.orders.update_fulfill(
    site_id="580e63e98c9a982ac9b8b741",
    order_id="5e8518516e147040726cc415",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `str` — Unique identifier for an Order
    
</dd>
</dl>

<dl>
<dd>

**send_order_fulfilled_email:** `typing.Optional[bool]` — Whether or not the Order Fulfilled email should be sent
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/webflow/orders/client.py">update_unfulfill</a>(...) -> Order</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an order's status to unfulfilled

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.orders.update_unfulfill(
    site_id="580e63e98c9a982ac9b8b741",
    order_id="5e8518516e147040726cc415",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `str` — Unique identifier for an Order
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/webflow/orders/client.py">refund</a>(...) -> Order</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This API will reverse a Stripe charge and refund an order back to a
customer. It will also set the order's status to `refunded`.

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.orders.refund(
    site_id="580e63e98c9a982ac9b8b741",
    order_id="5e8518516e147040726cc415",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `str` — Unique identifier for an Order
    
</dd>
</dl>

<dl>
<dd>

**reason:** `typing.Optional[OrdersRefundRequestReason]` — The reason for the refund
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Inventory
<details><summary><code>client.inventory.<a href="src/webflow/inventory/client.py">list</a>(...) -> InventoryItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the current inventory levels for a particular SKU item.

Required scope | `ecommerce:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.inventory.list(
    sku_collection_id="6377a7c4b7a79608c34a46f7",
    sku_id="5e8518516e147040726cc415",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sku_collection_id:** `str` — Unique identifier for a SKU collection. Use the List Collections API to find this ID.
    
</dd>
</dl>

<dl>
<dd>

**sku_id:** `str` — Unique identifier for a SKU
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inventory.<a href="src/webflow/inventory/client.py">update</a>(...) -> InventoryItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the current inventory levels for a particular SKU item.

Updates may be given in one or two methods, absolutely or incrementally.
- Absolute updates are done by setting `quantity` directly.
- Incremental updates are by specifying the inventory delta in `updateQuantity` which is then added to the `quantity` stored on the server.

Required scope | `ecommerce:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.inventory.update(
    sku_collection_id="6377a7c4b7a79608c34a46f7",
    sku_id="5e8518516e147040726cc415",
    inventory_type="infinite",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sku_collection_id:** `str` — Unique identifier for a SKU collection. Use the List Collections API to find this ID.
    
</dd>
</dl>

<dl>
<dd>

**sku_id:** `str` — Unique identifier for a SKU
    
</dd>
</dl>

<dl>
<dd>

**inventory_type:** `InventoryUpdateRequestInventoryType` — infinite or finite
    
</dd>
</dl>

<dl>
<dd>

**update_quantity:** `typing.Optional[float]` — Adds this quantity to currently store quantity. Can be negative.
    
</dd>
</dl>

<dl>
<dd>

**quantity:** `typing.Optional[float]` — Immediately sets quantity to this value.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ecommerce
<details><summary><code>client.ecommerce.<a href="src/webflow/ecommerce/client.py">get_settings</a>(...) -> EcommerceSettings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve ecommerce settings for a site.

Required scope | `ecommerce:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.ecommerce.get_settings(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Analyze Reports
<details><summary><code>client.analyze.reports.<a href="src/webflow/analyze/reports/client.py">traffic</a>(...) -> TrafficResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a daily time series of a single metric — sessions, users, or page views — over a time window.

Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.reports.traffic(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    metric_scope="session",
    bucket_time_zone="America/New_York",
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    referrer="google.com",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**metric_scope:** `TrafficMetricScope` — The unit each `count` data point is measured in.
    
</dd>
</dl>

<dl>
<dd>

**bucket_time_zone:** `AnalyzeBucketTimeZone` — IANA time zone used to align daily bucket boundaries.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[ReportsTrafficRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — Restrict the report to a single referrer domain.
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[TrafficFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `TrafficFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analyze.reports.<a href="src/webflow/analyze/reports/client.py">top_pages</a>(...) -> TopPagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the most-visited pages over a time window, ranked by `sortBy` (sessions, users, or page views).

Each row carries all three scope counts; `sortBy` only governs ordering. Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching.

Set `timeseries[bucketTimeZone]` to attach a daily page view `timeseries` to each row. Bucket counts are always page views regardless of `sortBy`. Row-level counts honor the requested sort, but the timeseries does not.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.reports.top_pages(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    sort_by="session",
    limit=1,
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    referrer="google.com",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[TopPagesSortBy]` — Metric used to rank rows in the response, descending. Defaults to `session`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rows to return. Defaults to `25`, up to a maximum of `250`.
    
</dd>
</dl>

<dl>
<dd>

**timeseries:** `typing.Optional[AnalyzeDailyTimeseriesQuery]` — Include a daily page view `timeseries` for each row, bucketed in the supplied IANA time zone. Omit this parameter to return ranked rows without per-page timeseries data.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[ReportsTopPagesRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — Restrict the report to a single referrer domain.
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[TopPagesFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `TopPagesFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analyze.reports.<a href="src/webflow/analyze/reports/client.py">top_dimensions</a>(...) -> TopDimensionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the top values within a chosen `dimension` — top countries, top traffic sources, top campaigns, top audiences, and so on — over a time window, ranked by sessions or users.

Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.reports.top_dimensions(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    dimension="country",
    metric_scope="session",
    limit=1,
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    referrer="google.com",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**dimension:** `TopDimensionsDimension` — The dimension whose top values are ranked. See `TopDimensionsDimension` for the supported values.
    
</dd>
</dl>

<dl>
<dd>

**metric_scope:** `TopDimensionsMetricScope` — The unit each row's `count` is measured in — sessions or users.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rows to return. Defaults to `25`, up to a maximum of `100`.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[ReportsTopDimensionsRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — Restrict the report to a single referrer domain.
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[TopDimensionsFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `TopDimensionsFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analyze.reports.<a href="src/webflow/analyze/reports/client.py">top_events</a>(...) -> TopEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the top events over a time window, ranked by how often they occurred.

Events are counted individually, not rolled up into sessions, users, or page views — so this report has no `metricScope`. Each row's `count` is how many times the event occurred. Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching.

Set `timeseries[bucketTimeZone]` to attach a daily event count `timeseries` to each row.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.reports.top_events(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    limit=1,
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rows to return. Defaults to `25`, up to a maximum of `250`.
    
</dd>
</dl>

<dl>
<dd>

**timeseries:** `typing.Optional[AnalyzeDailyTimeseriesQuery]` — Include a daily event count `timeseries` for each row, bucketed in the supplied IANA time zone. Omit this parameter to return ranked rows without per-event timeseries data.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[ReportsTopEventsRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[TopEventsFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `TopEventsFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analyze.reports.<a href="src/webflow/analyze/reports/client.py">time_on_page</a>(...) -> TimeOnPageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the average time on page over a time window — as a single aggregate value, or bucketed by day or week when `timeseries` is supplied.

Choose how the average is computed with `metricScope` (per session, user, or page view). Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.reports.time_on_page(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    metric_scope="session",
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    referrer="google.com",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**metric_scope:** `TimeOnPageMetricScope` — How the average time on page is computed — per session, user, or page view.
    
</dd>
</dl>

<dl>
<dd>

**timeseries:** `typing.Optional[TimeOnPageTimeseriesQuery]` — Include bucketed average time data using the supplied granularity and IANA time zone. Omit this parameter to return a single aggregate value for the requested window.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[ReportsTimeOnPageRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — Restrict the report to a single referrer domain.
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[TimeOnPageFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `TimeOnPageFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analyze.reports.<a href="src/webflow/analyze/reports/client.py">scroll_depth</a>(...) -> ScrollDepthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the scroll-depth distribution for the site over a time window. Each row reports the scroll depth (in pixels) that a share of page views reached, at fixed breakpoints of 75%, 50%, and 25% of page views.

Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching. Omit `deviceType` to include all devices.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.reports.scroll_depth(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    referrer="google.com",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[ReportsScrollDepthRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — Restrict the report to a single referrer domain.
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[ScrollDepthFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `ScrollDepthFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analyze.reports.<a href="src/webflow/analyze/reports/client.py">browser_window_height</a>(...) -> BrowserWindowHeightResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the average browser window height (in CSS pixels) for the site over a time window. The response wraps the single aggregate in a one-element `data` array for SDK uniformity with other Analyze reports.

Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching. Omit `deviceType` to include all devices.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.reports.browser_window_height(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    referrer="google.com",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[ReportsBrowserWindowHeightRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — Restrict the report to a single referrer domain.
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[BrowserWindowHeightFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `BrowserWindowHeightFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analyze.reports.<a href="src/webflow/analyze/reports/client.py">page_flow</a>(...) -> PageFlowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the pages visitors viewed immediately before or after a required anchor page over a time window, ranked by sessions, users, or page views.

For a CMS template instance, provide both `collectionId` and `itemSlug` with `pageId`. Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.reports.page_flow(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    direction="previous",
    metric_scope="session",
    page_id="65f1b2c4a8d3e5f7a9c1b2d3",
    collection_id="66abc1234567890abcdef012",
    item_slug="anchor-post",
    limit=1,
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    referrer="google.com",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**direction:** `PageFlowDirection` — Whether to return pages viewed immediately before or after the anchor page.
    
</dd>
</dl>

<dl>
<dd>

**metric_scope:** `PageFlowMetricScope` — The unit each row's `count` is measured in.
    
</dd>
</dl>

<dl>
<dd>

**page_id:** `str` — Identifier of the anchor Webflow page.
    
</dd>
</dl>

<dl>
<dd>

**collection_id:** `typing.Optional[str]` — Identifier of the CMS collection for an anchor template-page instance. Must be provided together with `itemSlug`, or both must be omitted.
    
</dd>
</dl>

<dl>
<dd>

**item_slug:** `typing.Optional[str]` — Slug of the CMS item for an anchor template-page instance. Must be provided together with `collectionId`, or both must be omitted.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rows to return. Defaults to `10`, up to a maximum of `100`.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[ReportsPageFlowRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — Restrict the report to a single referrer domain.
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[PageFlowFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `PageFlowFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Analyze Goals
<details><summary><code>client.analyze.goals.<a href="src/webflow/analyze/goals/client.py">list_goals</a>(...) -> GoalsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the goals configured for a site. This endpoint returns a list of goals, not a report. It takes no time window, filters, or other query parameters, and unknown query parameters return `400 analyze_input_validation`.

Each goal includes its type (`goalType`) and whether it's a site goal (`isSiteGoal`). Integration goals also include `integrationSource`, and HubSpot or Marketo form goals include the `formId`. Use a goal's `goalId` with [Get Goal Performance](/data/reference/analyze/goal-performance) to get its daily conversions.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.goals.list_goals(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analyze.goals.<a href="src/webflow/analyze/goals/client.py">goal_performance</a>(...) -> GoalPerformanceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns daily conversion counts for one goal over a time window, together with the goal's configuration (the same object [List Goals](/data/reference/analyze/list-goals) returns). Conversions are always counted as unique conversions.

Days are bucketed in `bucketTimeZone`, which defaults to `UTC`. An unknown `goal_id` returns `404`. A goal with no conversions in the window returns an empty `data` array. Filter the report with top-level query parameters (`country`, `deviceType`, `pagePath`, etc.) or via the `filter` parameter for multi-value and negation matching.

<Warning title="Analyze add-on required">This endpoint requires a workspace with the Analyze add-on.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Analyze request in flight at a time, across all Analyze endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.analyze.goals.goal_performance(
    site_id="580e63e98c9a982ac9b8b741",
    goal_id="198020177",
    start_time=datetime.datetime.fromisoformat("2026-04-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-04-08T00:00:00+00:00"),
    bucket_time_zone="America/New_York",
    device_type="desktop",
    country="US",
    page_path="/towels",
    traffic_source="SO",
    referrer="google.com",
    browser="Chrome",
    utm_campaign="dont-panic-2026",
    utm_medium="email",
    utm_source="hitchhikers-guide",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**goal_id:** `str` — Identifier of the goal, from `goalId` in [List Goals](/data/reference/analyze/list-goals). A numeric string, not a Webflow object ID.
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-01T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be on or after `2025-04-09T00:00:00Z`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the reporting window. Must be a UTC timestamp in ISO 8601 / RFC 3339 format ending in `Z` (for example, `2026-04-08T00:00:00Z`); numeric offsets such as `-04:00` or `+00:00` are not accepted. Must be greater than `startTime` and within 100 days of it.
    
</dd>
</dl>

<dl>
<dd>

**bucket_time_zone:** `typing.Optional[AnalyzeBucketTimeZone]` — IANA time zone used to align daily bucket boundaries. Defaults to `UTC`.
    
</dd>
</dl>

<dl>
<dd>

**device_type:** `typing.Optional[GoalsGoalPerformanceRequestDeviceType]` — Restrict the report to a single device type.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Restrict the report to a single country. ISO 3166-1 alpha-2 (two letters, normalized to uppercase).
    
</dd>
</dl>

<dl>
<dd>

**page_path:** `typing.Optional[str]` — Restrict the report to a single page path.
    
</dd>
</dl>

<dl>
<dd>

**traffic_source:** `typing.Optional[str]` — Restrict the report to a single traffic source code (for example, `SO` for Organic Search).
    
</dd>
</dl>

<dl>
<dd>

**referrer:** `typing.Optional[str]` — Restrict the report to a single referrer domain.
    
</dd>
</dl>

<dl>
<dd>

**browser:** `typing.Optional[str]` — Restrict the report to a single browser.
    
</dd>
</dl>

<dl>
<dd>

**utm_campaign:** `typing.Optional[str]` — Restrict the report to a single `utm_campaign` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_medium:** `typing.Optional[str]` — Restrict the report to a single `utm_medium` value.
    
</dd>
</dl>

<dl>
<dd>

**utm_source:** `typing.Optional[str]` — Restrict the report to a single `utm_source` value.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[GoalPerformanceFilter]` 

Filter the report by dimension. Use bracket notation. Scalars take a single value (`filter[country][eq]=US`, `filter[country][ne]=US`). Arrays use indexed brackets (`filter[country][in][0]=US&filter[country][in][1]=CA`, `filter[country][nin][0]=US&filter[country][nin][1]=CA`).
Each dimension entry takes at least one of `eq`, `in`, `ne`, or `nin`. Filter a given dimension in one place — either a top-level query parameter or a `filter` entry. See the `GoalPerformanceFilter` schema for the full list of supported dimensions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Collections Fields
<details><summary><code>client.collections.fields.<a href="src/webflow/collections/fields/client.py">create</a>(...) -> FieldCreate</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a custom field in a collection.

Field validation is currently not available through the API.

Bulk creation of fields is not supported with this endpoint. To add multiple fields at once, include them when you [create the collection.](/data/v2.0.0/reference/cms/collections/create)

Required scope | `cms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, StaticField
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.fields.create(
    collection_id="580e63fc8c9a982ac9b8b745",
    request=StaticField(
        id="562ac0395358780a1f5e6fbc",
        is_editable=True,
        is_required=False,
        type="RichText",
        display_name="Post Body",
        help_text="Add the body of your post here",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**request:** `FieldCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.fields.<a href="src/webflow/collections/fields/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a custom field in a collection. This endpoint does not currently support bulk deletion.

Required scope | `cms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.fields.delete(
    collection_id="580e63fc8c9a982ac9b8b745",
    field_id="580e63fc8c9a982ac9b8b745",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**field_id:** `str` — Unique identifier for a Field in a collection
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.fields.<a href="src/webflow/collections/fields/client.py">update</a>(...) -> Field</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a custom field in a collection.

Required scope | `cms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.fields.update(
    collection_id="580e63fc8c9a982ac9b8b745",
    field_id="580e63fc8c9a982ac9b8b745",
    is_required=False,
    display_name="Post Body",
    help_text="Add the body of your post here",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**field_id:** `str` — Unique identifier for a Field in a collection
    
</dd>
</dl>

<dl>
<dd>

**is_required:** `typing.Optional[bool]` — Define whether a field is required in a collection
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `typing.Optional[str]` — The name of a field
    
</dd>
</dl>

<dl>
<dd>

**help_text:** `typing.Optional[str]` — Additional text to help anyone filling out this field
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Collections Items
<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">list_items</a>(...) -> CollectionItemList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

List of all Items within a Collection.

<Note>
  This endpoint supports:

  - Custom `filter[...]` queries support up to 10 filter terms and 2 text-search terms per request.
  - Custom `sort[...]` queries support up to 3 sort fields per request.
</Note>

Required scope | `CMS:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.list_items(
    collection_id="580e63fc8c9a982ac9b8b745",
    cms_locale_id="cmsLocaleId",
    offset=1,
    limit=1,
    name="name",
    slug="slug",
    sort_by="createdOn",
    sort_order="asc",
    translatable="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**cms_locale_id:** `typing.Optional[str]` — Unique identifier for a CMS Locale. This UID is different from the Site locale identifier and is listed as `cmsLocaleId` in the Sites response. To query multiple locales, input a comma separated string.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Filter by the exact name of the item(s)
    
</dd>
</dl>

<dl>
<dd>

**slug:** `typing.Optional[str]` — Filter by the exact slug of the item
    
</dd>
</dl>

<dl>
<dd>

**created_on:** `typing.Optional[ItemsListItemsRequestCreatedOn]` — Filter by the creation date of the item(s)
    
</dd>
</dl>

<dl>
<dd>

**last_published:** `typing.Optional[ItemsListItemsRequestLastPublished]` — Filter by the last published date of the item(s)
    
</dd>
</dl>

<dl>
<dd>

**last_updated:** `typing.Optional[ItemsListItemsRequestLastUpdated]` — Filter by the last updated date of the item(s)
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[typing.Dict[str, typing.Optional[ItemsListItemsRequestFilterValue]]]` 

Filter collection items by custom field values. Use bracket notation:
`filter[<fieldSlug>][<operator>]=<value>`.

Example: `filter[price][gte]=10&filter[price][lte]=100&filter[name][contains]=shirt`.

Filters are combined with AND. You can combine custom field filters with top-level filters such as `name`, `slug`, `createdOn`, `lastPublished`, and `lastUpdated`. OR logic and nested filter groups are not supported on GET requests.

More filter terms can increase request latency.

Supported operators by field type:

| Field type | Supported operators |
| --- | --- |
| `id` | `eq`, `ne`, `in`, `nin` |
| `PlainText` | `eq`, `ne`, `in`, `nin`, `contains`, `ncontains`, `exists` |
| `Number` | `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`, `exists` |
| `Switch` | `eq`, `ne`, `in`, `nin`, `exists` |
| `DateTime` | `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`, `exists` |
| `Email`, `Phone`, `Link` | `eq`, `ne`, `in`, `nin`, `contains`, `ncontains`, `exists` |
| `Color` | `eq`, `ne`, `in`, `nin`, `exists` |
| `Reference` | `eq`, `ne`, `in`, `nin`, `exists` |
| `Option` | `eq`, `ne`, `in`, `nin` |
| `RichText`, `Image`, `MultiImage`, `VideoLink`, `MultiReference` | `exists` |

`contains` and `ncontains` are case-insensitive. `ncontains` also matches items where the field is empty or not set.

`exists=true` matches items where the field has a value. `exists=false` matches items where the field is missing or null. For `Switch` fields, `false` is still a set value.

Value formats:

| Field type | Value format |
| --- | --- |
| `Number` | A valid number, such as `10` or `12.5` |
| `Switch` | `true` or `false` |
| `DateTime` | ISO 8601 date-time string |
| `id`, `Reference` | 24-character item ID |
| `Option` | Option ID |
| `in`, `nin` | Comma-separated list, up to 100 values |

Invalid fields, invalid values, and operators that do not apply to a field type return a `400 BadArgument` response.
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[ItemsListItemsRequestSortBy]` — Sort results by the provided value
    
</dd>
</dl>

<dl>
<dd>

**sort_order:** `typing.Optional[ItemsListItemsRequestSortOrder]` — Sorts the results by asc or desc
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[typing.Dict[str, typing.Optional[ItemsListItemsRequestSortValue]]]` 

Sort collection items by custom fields using bracket notation: `sort[<fieldSlug>]=<asc|desc>`.

- Example: `sort[price]=desc`
- Multiple sort fields are applied in query-string order. When `sort[...]` is provided, it takes precedence over `sortBy` and `sortOrder`.
- Sortable field types: `PlainText`, `Email`, `Phone`, `Number`, `DateTime`, and `Switch`.
- Unknown fields, invalid sort directions, and non-sortable field types return a `400 BadArgument` response.
    
</dd>
</dl>

<dl>
<dd>

**translatable:** `typing.Optional[str]` 

Unique identifier for the secondary Locale you're translating **into**. Returns only content that hasn't been excluded from translation for that locale.

This is independent of `localeId`, which selects which version of the content is returned. To fetch the source text to translate, request the primary locale's content and set `translatable` to the locale you're translating into:

`?localeId={primary locale id}&translatable={target locale id}`

Only exclusion rules scoped to manual translation are respected — rules scoped only to automatic translation don't affect this parameter's response.

Omitting `translatable` returns the same response as if this parameter didn't exist. The value must be the id of one of the site's secondary locales — the primary locale id, or any other value, returns a `400` error. Requires translation exclusions to be enabled for the site; if they aren't, the request returns a `403` error.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">create_item</a>(...) -> CollectionItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Create Item(s) in a Collection.

<Note title="Use Create Items for new integrations">
  This endpoint remains supported. New integrations should use [Create Items](/data/reference/cms/collection-items/staged-items/create-items), which accepts both request shapes below and can create an item in several locales under one ID. [This guide to creating items](/data/docs/working-with-the-cms/create-items) shows how each shape maps.
</Note>

This endpoint accepts two request shapes, and a request must use one or the other:

- **Single item** — send `fieldData` at the top level. Set `cmsLocaleId` to create the item in a specific locale.
- **Multiple items** — send an `items` array with at least one entry. Each entry needs its own `fieldData`, and can set its own `cmsLocaleId`, `isDraft`, and `isArchived`. The API ignores any other property on an entry.

```json
{
  "items": [
    {
      "isArchived": false,
      "isDraft": false,
      "fieldData": {
        "name": "Senior Data Analyst",
        "slug": "senior-data-analyst"
      }
    },
    {
      "isArchived": false,
      "isDraft": false,
      "fieldData": {
        "name": "Product Manager",
        "slug": "product-manager"
      }
    }
  ]
}
```

A request that carries both `fieldData` and `items` returns a `400`.

To create an item in several locales under one ID, use [Create Items](/data/reference/cms/collection-items/staged-items/create-items).

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, CollectionItemPostSingle, CollectionItemPostSingleFieldData
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.create_item(
    collection_id="580e63fc8c9a982ac9b8b745",
    skip_invalid_files=True,
    request=CollectionItemPostSingle(
        is_archived=False,
        is_draft=False,
        field_data=CollectionItemPostSingleFieldData(
            name="The Hitchhiker\'s Guide to the Galaxy",
            slug="hitchhikers-guide-to-the-galaxy",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**request:** `ItemsCreateItemRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**skip_invalid_files:** `typing.Optional[bool]` — When true, invalid files are skipped and processing continues. When false, the entire request fails if any file is invalid.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">delete_items</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete Items from a Collection.

<Tip title="Localization Tip">Items will only be deleted in the primary locale unless a `cmsLocaleId` is included in the request.</Tip>

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.collections.items import ItemsDeleteItemsRequestItemsItem

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.delete_items(
    collection_id="580e63fc8c9a982ac9b8b745",
    items=[
        ItemsDeleteItemsRequestItemsItem(
            id="580e64008c9a982ac9b8b754",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[ItemsDeleteItemsRequestItemsItem]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">update_items</a>(...) -> ItemsUpdateItemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Update a single item or multiple items in a Collection.

The limit for this endpoint is 100 items.

<Tip title="Localization Tip">Items will only be updated in the primary locale, unless a `cmsLocaleId` is included in the request.</Tip>

<Note title="Draft status behavior">
  `isDraft: true` doesn't unpublish an item. The resulting status depends on whether the item has been published before:

  - **Item that has never been published:** the item gets a `Draft` status.
  - **Already-published item:** the item gets a `Changes in draft` status. The live item stays published, and your changes are held back until you publish them.

  Setting `isDraft: false` queues the item to publish on the next site publish. To remove an item from the live site, use [Unpublish Live Collection Items](/data/reference/cms/collection-items/live-items/delete-items-live). For the full status mapping, see [Publishing with the CMS API](/data/docs/working-with-the-cms/publishing).
</Note>

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, CollectionItemWithIdInput, CollectionItemWithIdInputFieldData
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.update_items(
    collection_id="580e63fc8c9a982ac9b8b745",
    skip_invalid_files=True,
    items=[
        CollectionItemWithIdInput(
            id="66f6ed9576ddacf3149d5ea6",
            cms_locale_id="66f6e966c9e1dc700a857ca5",
            field_data=CollectionItemWithIdInputFieldData(
                name="Ne Paniquez Pas",
                slug="ne-paniquez-pas",
            ),
        ),
        CollectionItemWithIdInput(
            id="66f6ed9576ddacf3149d5ea6",
            cms_locale_id="66f6e966c9e1dc700a857ca4",
            field_data=CollectionItemWithIdInputFieldData(
                name="No Entrar en Pánico",
                slug="no-entrar-en-panico",
            ),
        ),
        CollectionItemWithIdInput(
            id="66f6ed9576ddacf3149d5eaa",
            cms_locale_id="66f6e966c9e1dc700a857ca5",
            field_data=CollectionItemWithIdInputFieldData(
                name="Au Revoir et Merci pour Tous les Poissons",
                slug="au-revoir-et-merci",
            ),
        ),
        CollectionItemWithIdInput(
            id="66f6ed9576ddacf3149d5eaa",
            cms_locale_id="66f6e966c9e1dc700a857ca4",
            field_data=CollectionItemWithIdInputFieldData(
                name="Hasta Luego y Gracias por Todo el Pescado",
                slug="hasta-luego-y-gracias",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**skip_invalid_files:** `typing.Optional[bool]` — When true, invalid files are skipped and processing continues. When false, the entire request fails if any file is invalid.
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.Optional[typing.List[CollectionItemWithIdInput]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">list_items_live</a>(...) -> CollectionItemList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

List all published items in a collection.

<Tip title="Serve data with the Content Delivery API">
  Serving data to applications in real-time? Use the Content Delivery API at `api-cdn.webflow.com` for better performance. The CDN-backed endpoint is optimized for high-volume reads, while the Data API is designed for writes and management operations.
</Tip>

<Note>
  This endpoint supports:

  - Custom `filter[...]` queries support up to 10 filter terms and 2 text-search terms per request.
  - Custom `sort[...]` queries support up to 3 sort fields per request.
</Note>

Required scope | `CMS:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.list_items_live(
    collection_id="580e63fc8c9a982ac9b8b745",
    cms_locale_id="cmsLocaleId",
    offset=1,
    limit=1,
    name="name",
    slug="slug",
    sort_by="createdOn",
    sort_order="asc",
    translatable="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**cms_locale_id:** `typing.Optional[str]` — Unique identifier for a CMS Locale. This UID is different from the Site locale identifier and is listed as `cmsLocaleId` in the Sites response. To query multiple locales, input a comma separated string.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Filter by the exact name of the item(s)
    
</dd>
</dl>

<dl>
<dd>

**slug:** `typing.Optional[str]` — Filter by the exact slug of the item
    
</dd>
</dl>

<dl>
<dd>

**created_on:** `typing.Optional[ItemsListItemsLiveRequestCreatedOn]` — Filter by the creation date of the item(s)
    
</dd>
</dl>

<dl>
<dd>

**last_published:** `typing.Optional[ItemsListItemsLiveRequestLastPublished]` — Filter by the last published date of the item(s)
    
</dd>
</dl>

<dl>
<dd>

**last_updated:** `typing.Optional[ItemsListItemsLiveRequestLastUpdated]` — Filter by the last updated date of the item(s)
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[typing.Dict[str, typing.Optional[ItemsListItemsLiveRequestFilterValue]]]` 

Filter collection items by custom field values. Use bracket notation:
`filter[<fieldSlug>][<operator>]=<value>`.

Example: `filter[price][gte]=10&filter[price][lte]=100&filter[name][contains]=shirt`.

Filters are combined with AND. You can combine custom field filters with top-level filters such as `name`, `slug`, `createdOn`, `lastPublished`, and `lastUpdated`. OR logic and nested filter groups are not supported on GET requests.

More filter terms can increase request latency.

Supported operators by field type:

| Field type | Supported operators |
| --- | --- |
| `id` | `eq`, `ne`, `in`, `nin` |
| `PlainText` | `eq`, `ne`, `in`, `nin`, `contains`, `ncontains`, `exists` |
| `Number` | `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`, `exists` |
| `Switch` | `eq`, `ne`, `in`, `nin`, `exists` |
| `DateTime` | `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`, `exists` |
| `Email`, `Phone`, `Link` | `eq`, `ne`, `in`, `nin`, `contains`, `ncontains`, `exists` |
| `Color` | `eq`, `ne`, `in`, `nin`, `exists` |
| `Reference` | `eq`, `ne`, `in`, `nin`, `exists` |
| `Option` | `eq`, `ne`, `in`, `nin` |
| `RichText`, `Image`, `MultiImage`, `VideoLink`, `MultiReference` | `exists` |

`contains` and `ncontains` are case-insensitive. `ncontains` also matches items where the field is empty or not set.

`exists=true` matches items where the field has a value. `exists=false` matches items where the field is missing or null. For `Switch` fields, `false` is still a set value.

Value formats:

| Field type | Value format |
| --- | --- |
| `Number` | A valid number, such as `10` or `12.5` |
| `Switch` | `true` or `false` |
| `DateTime` | ISO 8601 date-time string |
| `id`, `Reference` | 24-character item ID |
| `Option` | Option ID |
| `in`, `nin` | Comma-separated list, up to 100 values |

Invalid fields, invalid values, and operators that do not apply to a field type return a `400 BadArgument` response.
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[ItemsListItemsLiveRequestSortBy]` — Sort results by the provided value
    
</dd>
</dl>

<dl>
<dd>

**sort_order:** `typing.Optional[ItemsListItemsLiveRequestSortOrder]` — Sorts the results by asc or desc
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[typing.Dict[str, typing.Optional[ItemsListItemsLiveRequestSortValue]]]` 

Sort collection items by custom fields using bracket notation: `sort[<fieldSlug>]=<asc|desc>`.

- Example: `sort[price]=desc`
- Multiple sort fields are applied in query-string order. When `sort[...]` is provided, it takes precedence over `sortBy` and `sortOrder`.
- Sortable field types: `PlainText`, `Email`, `Phone`, `Number`, `DateTime`, and `Switch`.
- Unknown fields, invalid sort directions, and non-sortable field types return a `400 BadArgument` response.
    
</dd>
</dl>

<dl>
<dd>

**translatable:** `typing.Optional[str]` 

Unique identifier for the secondary Locale you're translating **into**. Returns only content that hasn't been excluded from translation for that locale.

This is independent of `localeId`, which selects which version of the content is returned. To fetch the source text to translate, request the primary locale's content and set `translatable` to the locale you're translating into:

`?localeId={primary locale id}&translatable={target locale id}`

Only exclusion rules scoped to manual translation are respected — rules scoped only to automatic translation don't affect this parameter's response.

Omitting `translatable` returns the same response as if this parameter didn't exist. The value must be the id of one of the site's secondary locales — the primary locale id, or any other value, returns a `400` error. Requires translation exclusions to be enabled for the site; if they aren't, the request returns a `403` error.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">create_item_live</a>(...) -> CollectionItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Create item(s) in a collection that will be immediately published to the live site.

This endpoint accepts two request shapes, and a request must use one or the other:

- **Single item** — send `fieldData` at the top level. Set `cmsLocaleId` to create the item in a specific locale.
- **Multiple items** — send an `items` array with at least one entry. Each entry needs its own `fieldData`, and can set its own `cmsLocaleId`, `isDraft`, and `isArchived`. The API ignores any other property on an entry.

```json
{
  "items": [
    {
      "isArchived": false,
      "isDraft": false,
      "fieldData": {
        "name": "Senior Data Analyst",
        "slug": "senior-data-analyst"
      }
    },
    {
      "isArchived": false,
      "isDraft": false,
      "fieldData": {
        "name": "Product Manager",
        "slug": "product-manager"
      }
    }
  ]
}
```

A request that carries both `fieldData` and `items` returns a `400`.

To create items in several locales, use [Create Items](/data/reference/cms/collection-items/staged-items/create-items) and then [Publish Collection Item(s)](/data/reference/cms/collection-items/staged-items/publish-item). Create Items writes staged content only.

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, CollectionItem, CollectionItemFieldData
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.create_item_live(
    collection_id="580e63fc8c9a982ac9b8b745",
    skip_invalid_files=True,
    request=CollectionItem(
        is_archived=False,
        is_draft=False,
        field_data=CollectionItemFieldData(
            name="The Hitchhiker\'s Guide to the Galaxy",
            slug="hitchhikers-guide-to-the-galaxy",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**request:** `ItemsCreateItemLiveRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**skip_invalid_files:** `typing.Optional[bool]` — When true, invalid files are skipped and processing continues. When false, the entire request fails if any file is invalid.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">delete_items_live</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Unpublish up to 100 items from the live site and set the `isDraft` property to `true`.

<Tip title="Localization Tip">Items will only be unpublished in the primary locale unless a `cmsLocaleId` is included in the request.</Tip>

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.collections.items import ItemsDeleteItemsLiveRequestItemsItem

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.delete_items_live(
    collection_id="580e63fc8c9a982ac9b8b745",
    items=[
        ItemsDeleteItemsLiveRequestItemsItem(
            id="580e64008c9a982ac9b8b754",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[ItemsDeleteItemsLiveRequestItemsItem]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">update_items_live</a>(...) -> CollectionItemListNoPagination</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Update a single published item or multiple published items (up to 100) in a Collection

<Tip title="Localization Tip">Items will only be updated in the primary locale, unless a `cmsLocaleId` is included in the request.</Tip>

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, CollectionItemWithIdInput, CollectionItemWithIdInputFieldData
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.update_items_live(
    collection_id="580e63fc8c9a982ac9b8b745",
    skip_invalid_files=True,
    items=[
        CollectionItemWithIdInput(
            id="66f6ed9576ddacf3149d5ea6",
            cms_locale_id="66f6e966c9e1dc700a857ca5",
            field_data=CollectionItemWithIdInputFieldData(
                name="Ne Paniquez Pas",
                slug="ne-paniquez-pas",
            ),
        ),
        CollectionItemWithIdInput(
            id="66f6ed9576ddacf3149d5ea6",
            cms_locale_id="66f6e966c9e1dc700a857ca4",
            field_data=CollectionItemWithIdInputFieldData(
                name="No Entrar en Pánico",
                slug="no-entrar-en-panico",
            ),
        ),
        CollectionItemWithIdInput(
            id="66f6ed9576ddacf3149d5eaa",
            cms_locale_id="66f6e966c9e1dc700a857ca5",
            field_data=CollectionItemWithIdInputFieldData(
                name="Au Revoir et Merci pour Tous les Poissons",
                slug="au-revoir-et-merci",
            ),
        ),
        CollectionItemWithIdInput(
            id="66f6ed9576ddacf3149d5eaa",
            cms_locale_id="66f6e966c9e1dc700a857ca4",
            field_data=CollectionItemWithIdInputFieldData(
                name="Hasta Luego y Gracias por Todo el Pescado",
                slug="hasta-luego-y-gracias",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**skip_invalid_files:** `typing.Optional[bool]` — When true, invalid files are skipped and processing continues. When false, the entire request fails if any file is invalid.
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.Optional[typing.List[CollectionItemWithIdInput]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">create_items</a>(...) -> BulkCollectionItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Create an item or multiple items in a CMS Collection across multiple corresponding locales.

<Note title="Use Create Items for new integrations">
  This endpoint remains supported. New integrations should use [Create Items](/data/reference/cms/collection-items/staged-items/create-items), which does everything this endpoint does and can also add locale variants to an existing item. [This guide to creating items](/data/docs/working-with-the-cms/create-items) shows how the request shape maps.
</Note>

<Note>
  - This endpoint can create up to 100 items in a request.
  - If the `cmsLocaleIds` parameter is not included in the request, an item will only be created in the primary locale.
</Note>

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.collections.items import SingleCmsItem

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.create_items(
    collection_id="580e63fc8c9a982ac9b8b745",
    skip_invalid_files=True,
    cms_locale_ids=[
        "66f6e966c9e1dc700a857ca3",
        "66f6e966c9e1dc700a857ca4",
        "66f6e966c9e1dc700a857ca5"
    ],
    is_archived=False,
    is_draft=False,
    field_data=SingleCmsItem(
        name="Don’t Panic",
        slug="dont-panic",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**field_data:** `CreateBulkCollectionItemRequestBodyFieldData` 
    
</dd>
</dl>

<dl>
<dd>

**skip_invalid_files:** `typing.Optional[bool]` — When true, invalid files are skipped and processing continues. When false, the entire request fails if any file is invalid.
    
</dd>
</dl>

<dl>
<dd>

**cms_locale_ids:** `typing.Optional[typing.List[str]]` — Array of identifiers for the locales where the item will be created
    
</dd>
</dl>

<dl>
<dd>

**is_archived:** `typing.Optional[bool]` — Indicates whether the item is archived.
    
</dd>
</dl>

<dl>
<dd>

**is_draft:** `typing.Optional[bool]` — Indicates whether the item is in draft state.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">insert_items</a>(...) -> ItemsInsertItemsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create one or more staged items in a CMS Collection.

Send an `items` array with `fieldData` for each item. By default, new items are created in the primary locale. To choose other locales or add variants to an existing item, expand the options below.

- **Publishing:** Set `isDraft: false` to queue an item for the next site publish. Items are created as drafts (`isDraft: true`) by default. To publish individual items, use [Publish Collection Item(s)](/data/reference/cms/collection-items/staged-items/publish-item).
- **Request limit:** Up to 100 items, counting every locale variant across all entries. One item in three locales counts as three; an item in the primary locale only counts as one.

Required scope | `cms:write`

<div className="create-items-options">
  <Accordion title="Create items in multiple locales">
    Each new item gets one ID. Its locale variants share that ID and the same `fieldData`.

    - **Selected locales:** Set `cmsLocaleIds` to the locale IDs you want to create the item in.
    - **All site locales:** Set `allCmsLocales: true` to include every current site locale, including the primary locale, without listing IDs.
    - **Primary locale only:** Omit both `cmsLocaleIds` and `allCmsLocales`.

    Use only one locale selector per entry. `allCmsLocales` is available only for new items and accepts only `true`; omit it instead of sending `false`.
  </Accordion>

  <Accordion title="Add locale variants to an existing item">
    Set `id` to an existing item's ID and provide the new locales in `cmsLocaleIds`. The variants reuse that ID. The item must exist and must not already have a variant in any requested locale.

    Send the source content in `fieldData` as a starting point for translators. To provide different content per locale, send multiple entries with the same `id`, each with one locale in `cmsLocaleIds` and its own `fieldData`.
  </Accordion>

  <Accordion title="Validation and errors">
    These requests return a `400`:

    - Combining `allCmsLocales` with `cmsLocaleIds` (even an empty array) or `id`.
    - Setting `allCmsLocales` to `false`, a string, or `null`.
    - Sending unrecognized properties, including singular `cmsLocaleId`. Use `cmsLocaleIds` (plural).
    - Repeating a locale within one entry, or the same `id`/locale pair across entries.

    Check the response's `message` and `details` for validation errors. Some errors identify an entry, such as `items[2].cmsLocaleIds`. Invalid locale selector combinations return a message with an empty `details` array.
  </Accordion>
</div>

Moving from `POST /items` or `POST /items/bulk`? See [Creating collection items](/data/docs/working-with-the-cms/create-items) for request mappings.

Rich Text fields can include Webflow components. See [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for markup and constraints.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, InsertCollectionItem, InsertCollectionItemFieldData
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.insert_items(
    collection_id="580e63fc8c9a982ac9b8b745",
    skip_invalid_files=True,
    items=[
        InsertCollectionItem(
            field_data=InsertCollectionItemFieldData(
                name="Mostly Harmless",
                slug="mostly-harmless",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[InsertCollectionItem]` — The items to create. A request can create up to 100 items, counted as the sum of the locales across every entry. An `allCmsLocales: true` entry counts once per current site locale; a new-item entry with neither locale selector counts as one.
    
</dd>
</dl>

<dl>
<dd>

**skip_invalid_files:** `typing.Optional[bool]` — When true, invalid files are skipped and processing continues. When false, the entire request fails if any file is invalid.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">get_item</a>(...) -> CollectionItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Get details of a selected Collection Item.

Required scope | `CMS:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.get_item(
    collection_id="580e63fc8c9a982ac9b8b745",
    item_id="580e64008c9a982ac9b8b754",
    cms_locale_id="cmsLocaleId",
    translatable="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**item_id:** `str` — Unique identifier for an Item
    
</dd>
</dl>

<dl>
<dd>

**cms_locale_id:** `typing.Optional[str]` — Unique identifier for a CMS Locale. This UID is different from the Site locale identifier and is listed as `cmsLocaleId` in the Sites response. This endpoint returns a single item, so it accepts one locale. To retrieve an item in several locales, use [List Collection Items](/data/reference/cms/collection-items/staged-items/list-items) with `filter[id][eq]` and a comma separated `cmsLocaleId`.
    
</dd>
</dl>

<dl>
<dd>

**translatable:** `typing.Optional[str]` 

Unique identifier for the secondary Locale you're translating **into**. Returns only content that hasn't been excluded from translation for that locale.

This is independent of `localeId`, which selects which version of the content is returned. To fetch the source text to translate, request the primary locale's content and set `translatable` to the locale you're translating into:

`?localeId={primary locale id}&translatable={target locale id}`

Only exclusion rules scoped to manual translation are respected — rules scoped only to automatic translation don't affect this parameter's response.

Omitting `translatable` returns the same response as if this parameter didn't exist. The value must be the id of one of the site's secondary locales — the primary locale id, or any other value, returns a `400` error. Requires translation exclusions to be enabled for the site; if they aren't, the request returns a `403` error.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">delete_item</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an item from a collection.

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.delete_item(
    collection_id="580e63fc8c9a982ac9b8b745",
    item_id="580e64008c9a982ac9b8b754",
    cms_locale_id="cmsLocaleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**item_id:** `str` — Unique identifier for an Item
    
</dd>
</dl>

<dl>
<dd>

**cms_locale_id:** `typing.Optional[str]` — Unique identifier for a CMS Locale. This UID is different from the Site locale identifier and is listed as `cmsLocaleId` in the Sites response. To query multiple locales, input a comma separated string.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">update_item</a>(...) -> CollectionItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Update a selected Item in a Collection.

<Note title="Draft status behavior">
  `isDraft: true` doesn't unpublish an item. The resulting status depends on whether the item has been published before:

  - **Item that has never been published:** the item gets a `Draft` status.
  - **Already-published item:** the item gets a `Changes in draft` status. The live item stays published, and your changes are held back until you publish them.

  Setting `isDraft: false` queues the item to publish on the next site publish. To remove an item from the live site, use [Unpublish Live Collection Items](/data/reference/cms/collection-items/live-items/delete-items-live). For the full status mapping, see [Publishing with the CMS API](/data/docs/working-with-the-cms/publishing).
</Note>

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, CollectionItemPatchSingleFieldData
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.update_item(
    collection_id="580e63fc8c9a982ac9b8b745",
    item_id="580e64008c9a982ac9b8b754",
    skip_invalid_files=True,
    is_archived=False,
    is_draft=False,
    field_data=CollectionItemPatchSingleFieldData(
        name="The Hitchhiker\'s Guide to the Galaxy",
        slug="hitchhikers-guide-to-the-galaxy",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**item_id:** `str` — Unique identifier for an Item
    
</dd>
</dl>

<dl>
<dd>

**request:** `CollectionItemPatchSingle` 
    
</dd>
</dl>

<dl>
<dd>

**skip_invalid_files:** `typing.Optional[bool]` — When true, invalid files are skipped and processing continues. When false, the entire request fails if any file is invalid.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">get_item_live</a>(...) -> CollectionItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Get details of a selected Collection live Item.

<Tip title="Serve data with the Content Delivery API">
  Serving data to applications in real-time? Use the Content Delivery API at `api-cdn.webflow.com` for better performance. The CDN-backed endpoint is optimized for high-volume reads, while the Data API is designed for writes and management operations.
</Tip>

Required scope | `CMS:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.get_item_live(
    collection_id="580e63fc8c9a982ac9b8b745",
    item_id="580e64008c9a982ac9b8b754",
    cms_locale_id="cmsLocaleId",
    translatable="65427cf400e02b306eaa04a0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**item_id:** `str` — Unique identifier for an Item
    
</dd>
</dl>

<dl>
<dd>

**cms_locale_id:** `typing.Optional[str]` — Unique identifier for a CMS Locale. This UID is different from the Site locale identifier and is listed as `cmsLocaleId` in the Sites response. This endpoint returns a single item, so it accepts one locale. To retrieve an item in several locales, use [List Collection Items](/data/reference/cms/collection-items/staged-items/list-items) with `filter[id][eq]` and a comma separated `cmsLocaleId`.
    
</dd>
</dl>

<dl>
<dd>

**translatable:** `typing.Optional[str]` 

Unique identifier for the secondary Locale you're translating **into**. Returns only content that hasn't been excluded from translation for that locale.

This is independent of `localeId`, which selects which version of the content is returned. To fetch the source text to translate, request the primary locale's content and set `translatable` to the locale you're translating into:

`?localeId={primary locale id}&translatable={target locale id}`

Only exclusion rules scoped to manual translation are respected — rules scoped only to automatic translation don't affect this parameter's response.

Omitting `translatable` returns the same response as if this parameter didn't exist. The value must be the id of one of the site's secondary locales — the primary locale id, or any other value, returns a `400` error. Requires translation exclusions to be enabled for the site; if they aren't, the request returns a `403` error.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">delete_item_live</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Unpublish a live item from the site and set the `isDraft` property to `true`.

For bulk unpublishing, please use [this endpoint.](/data/v2.0.0/reference/cms/collection-items/live-items/delete-items-live)

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.delete_item_live(
    collection_id="580e63fc8c9a982ac9b8b745",
    item_id="580e64008c9a982ac9b8b754",
    cms_locale_id="cmsLocaleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**item_id:** `str` — Unique identifier for an Item
    
</dd>
</dl>

<dl>
<dd>

**cms_locale_id:** `typing.Optional[str]` — Unique identifier for a CMS Locale. This UID is different from the Site locale identifier and is listed as `cmsLocaleId` in the Sites response. To query multiple locales, input a comma separated string.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">update_item_live</a>(...) -> CollectionItem</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Tip title="Components in Rich Text">
  Rich Text field values can contain Webflow component instances as `<wf-component>` markup — see [Components in Rich Text](/data/docs/working-with-the-cms/components-in-rich-text) for the markup grammar, how to find component and property IDs, and the write constraints.
</Tip>

Update a selected live Item in a Collection. The updates for this Item will be published to the live site.

Required scope | `CMS:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, CollectionItemPatchSingleFieldData
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.update_item_live(
    collection_id="580e63fc8c9a982ac9b8b745",
    item_id="580e64008c9a982ac9b8b754",
    skip_invalid_files=True,
    is_archived=False,
    is_draft=False,
    field_data=CollectionItemPatchSingleFieldData(
        name="The Hitchhiker\'s Guide to the Galaxy",
        slug="hitchhikers-guide-to-the-galaxy",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**item_id:** `str` — Unique identifier for an Item
    
</dd>
</dl>

<dl>
<dd>

**request:** `CollectionItemPatchSingle` 
    
</dd>
</dl>

<dl>
<dd>

**skip_invalid_files:** `typing.Optional[bool]` — When true, invalid files are skipped and processing continues. When false, the entire request fails if any file is invalid.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.collections.items.<a href="src/webflow/collections/items/client.py">publish_item</a>(...) -> ItemsPublishItemResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Publish an item or multiple items.

Publishing a draft item automatically sets `isDraft` to `false`.
You don't need to update the item's draft status before calling this endpoint.

Required scope | `cms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.collections.items import ItemIDs

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.collections.items.publish_item(
    collection_id="580e63fc8c9a982ac9b8b745",
    request=ItemIDs(
        item_ids=[
            "643fd856d66b6528195ee2ca",
            "643fd856d66b6528195ee2cb",
            "643fd856d66b6528195ee2cc"
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**collection_id:** `str` — Unique identifier for a Collection
    
</dd>
</dl>

<dl>
<dd>

**request:** `ItemsPublishItemRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Optimize Optimizations
<details><summary><code>client.optimize.optimizations.<a href="src/webflow/optimize/optimizations/client.py">list</a>(...) -> OptimizationListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the optimizations for an `optimizeId`, with each one's type, status, intervals, and current goals. Returns live and draft optimizations unless you set `status`.

Each report covers a date range within a single interval of an optimization. Use an interval's `start` and `end` to choose a report's `intervalStart` and `intervalEnd`.

Each interval lists its goals as they were when it started. `currentGoals` lists the optimization's goals as they're set up now, and each goal's `source` shows where it comes from. A report accepts a `goalId` from either list.

Results are sorted by `optimizationId`, and each optimization's intervals are listed oldest first. To get the next page, pass `nextCursor` as `cursor`.

<Warning title="Optimize required">This endpoint requires a Webflow site with the Optimize add-on, or a non-Webflow site that uses Optimize.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Optimize request in flight at a time, across all Optimize endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.optimize.optimizations.list(
    optimize_id="117420042",
    status=[
        "live",
        "draft"
    ],
    page_size=1,
    cursor="c2xhcnRpYmFydGZhc3Q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**optimize_id:** `str` — The Optimize ID, from [List Optimize IDs](/data/reference/optimize/list-optimize-ids).
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[typing.Union[OptimizationStatus, typing.Sequence[OptimizationStatus]]]` 

The statuses to include. Defaults to `live` and `draft`. Pass repeated values (`status=live&status=draft`) or a comma-separated list (`status=live,draft`).

A `cursor` keeps the statuses it was created with. When you pass a `cursor`, omit `status` or send the same statuses.
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — The maximum number of results to return. Defaults to `100`, up to `200`.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The `nextCursor` from a previous response, to get the next page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.optimize.optimizations.<a href="src/webflow/optimize/optimizations/client.py">summary</a>(...) -> OptimizationSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns each variation's sessions, users, conversions, and conversion rate for one goal, over a date range within one interval. Traditional tests and AI-optimized optimizations also include each variation's comparison with the base variation.

Value goals also include each variation's total value and average conversion value. Choose the goal with `goalId`, and narrow the results with `filter`.

<Warning title="Optimize required">This endpoint requires a Webflow site with the Optimize add-on, or a non-Webflow site that uses Optimize.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Optimize request in flight at a time, across all Optimize endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.optimize.optimizations.summary(
    optimize_id="117420042",
    optimization_id="417200971",
    interval_start=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    interval_end=datetime.datetime.fromisoformat("2026-09-15T00:00:00+00:00"),
    goal_id="198042421",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**optimize_id:** `str` — The Optimize ID, from [List Optimize IDs](/data/reference/optimize/list-optimize-ids).
    
</dd>
</dl>

<dl>
<dd>

**optimization_id:** `str` — The optimization ID, from [List Optimizations](/data/reference/optimize/list-optimizations).
    
</dd>
</dl>

<dl>
<dd>

**interval_start:** `datetime.datetime` — Start of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional. The date range must fall within a single interval of the optimization. A range that crosses from one interval into the next is rejected. Use an interval's `start` and `end` from [List Optimizations](/data/reference/optimize/list-optimizations). Can't be earlier than 18 months ago.
    
</dd>
</dl>

<dl>
<dd>

**interval_end:** `datetime.datetime` — End of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-15T00:00:00Z`, and later than `intervalStart`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**goal_id:** `typing.Optional[str]` 

The goal to measure. Defaults to the interval's first target goal, or its first goal if it has no target goal. Use a `goalId` from the interval's `goals` or from the optimization's `currentGoals`. See [List Optimization Goals](/data/reference/optimize/list-optimization-goals).

If the goal is in both lists, the report uses the interval's version. A goal from `currentGoals` is measured with its current settings over the whole date range, including dates before it was added to the optimization.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[OptimizeFilter]` 

Narrow the results to visitors who match dimension values. Use bracket notation with `in` or `nin` and indexed arrays, for example `filter[country][in][0]=US&filter[country][in][1]=GB&filter[customAttribute:towel][nin][0]=forgotten`.

Keys are dimension `id` values from [List Dimensions](/data/reference/optimize/list-dimensions), and values are raw `value` values from [List Dimension Values](/data/reference/optimize/list-dimension-values). Separate dimensions combine with AND. Values within one dimension combine with OR. A filter can name at most 20 dimensions, with at most 50 values per operator and 500 values in total.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.optimize.optimizations.<a href="src/webflow/optimize/optimizations/client.py">audience_insights</a>(...) -> OptimizationAudienceInsightsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns each variation's sessions, users, conversions, and conversion rate for each segment of one dimension, for one goal over a date range within one interval. Choose the dimension with `groupBy`.

Each segment also shows how the variation is trending against the base variation in that segment, and how confident that trend is. Choose the goal with `goalId`, and narrow the results with `filter`.

<Warning title="Optimize required">This endpoint requires a Webflow site with the Optimize add-on, or a non-Webflow site that uses Optimize.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Optimize request in flight at a time, across all Optimize endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.optimize.optimizations.audience_insights(
    optimize_id="117420042",
    optimization_id="417200971",
    interval_start=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    interval_end=datetime.datetime.fromisoformat("2026-09-15T00:00:00+00:00"),
    group_by="country",
    goal_id="198042421",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**optimize_id:** `str` — The Optimize ID, from [List Optimize IDs](/data/reference/optimize/list-optimize-ids).
    
</dd>
</dl>

<dl>
<dd>

**optimization_id:** `str` — The optimization ID, from [List Optimizations](/data/reference/optimize/list-optimizations).
    
</dd>
</dl>

<dl>
<dd>

**interval_start:** `datetime.datetime` — Start of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional. The date range must fall within a single interval of the optimization. A range that crosses from one interval into the next is rejected. Use an interval's `start` and `end` from [List Optimizations](/data/reference/optimize/list-optimizations). Can't be earlier than 18 months ago.
    
</dd>
</dl>

<dl>
<dd>

**interval_end:** `datetime.datetime` — End of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-15T00:00:00Z`, and later than `intervalStart`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**group_by:** `str` — The dimension to split results by, from [List Dimensions](/data/reference/optimize/list-dimensions). Accepts any dimension except `urlParameter`.
    
</dd>
</dl>

<dl>
<dd>

**goal_id:** `typing.Optional[str]` 

The goal to measure. Defaults to the interval's first target goal, or its first goal if it has no target goal. Use a `goalId` from the interval's `goals` or from the optimization's `currentGoals`. See [List Optimization Goals](/data/reference/optimize/list-optimization-goals).

If the goal is in both lists, the report uses the interval's version. A goal from `currentGoals` is measured with its current settings over the whole date range, including dates before it was added to the optimization.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[OptimizeFilter]` 

Narrow the results to visitors who match dimension values. Use bracket notation with `in` or `nin` and indexed arrays, for example `filter[country][in][0]=US&filter[country][in][1]=GB&filter[customAttribute:towel][nin][0]=forgotten`.

Keys are dimension `id` values from [List Dimensions](/data/reference/optimize/list-dimensions), and values are raw `value` values from [List Dimension Values](/data/reference/optimize/list-dimension-values). Separate dimensions combine with AND. Values within one dimension combine with OR. A filter can name at most 20 dimensions, with at most 50 values per operator and 500 values in total.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.optimize.optimizations.<a href="src/webflow/optimize/optimizations/client.py">trend</a>(...) -> OptimizationTrendResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns each variation's sessions, users, conversions, and conversion rate by day or week, for one goal over a date range within one interval. Traditional tests and AI-optimized optimizations also include each variation's comparison with the base variation.

Buckets use the account's time zone, returned as `timeZone`. For AI-optimized optimizations, `strength` covers the whole date range and is the same in every bucket. Choose the goal with `goalId`, and narrow the results with `filter`.

<Warning title="Optimize required">This endpoint requires a Webflow site with the Optimize add-on, or a non-Webflow site that uses Optimize.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Optimize request in flight at a time, across all Optimize endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.optimize.optimizations.trend(
    optimize_id="117420042",
    optimization_id="417200971",
    interval_start=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    interval_end=datetime.datetime.fromisoformat("2026-09-15T00:00:00+00:00"),
    granularity="daily",
    goal_id="198042421",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**optimize_id:** `str` — The Optimize ID, from [List Optimize IDs](/data/reference/optimize/list-optimize-ids).
    
</dd>
</dl>

<dl>
<dd>

**optimization_id:** `str` — The optimization ID, from [List Optimizations](/data/reference/optimize/list-optimizations).
    
</dd>
</dl>

<dl>
<dd>

**interval_start:** `datetime.datetime` — Start of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional. The date range must fall within a single interval of the optimization. A range that crosses from one interval into the next is rejected. Use an interval's `start` and `end` from [List Optimizations](/data/reference/optimize/list-optimizations). Can't be earlier than 18 months ago.
    
</dd>
</dl>

<dl>
<dd>

**interval_end:** `datetime.datetime` — End of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-15T00:00:00Z`, and later than `intervalStart`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**granularity:** `OptimizeTrendGranularity` — Whether to bucket results by day or by week.
    
</dd>
</dl>

<dl>
<dd>

**goal_id:** `typing.Optional[str]` 

The goal to measure. Defaults to the interval's first target goal, or its first goal if it has no target goal. Use a `goalId` from the interval's `goals` or from the optimization's `currentGoals`. See [List Optimization Goals](/data/reference/optimize/list-optimization-goals).

If the goal is in both lists, the report uses the interval's version. A goal from `currentGoals` is measured with its current settings over the whole date range, including dates before it was added to the optimization.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[OptimizeFilter]` 

Narrow the results to visitors who match dimension values. Use bracket notation with `in` or `nin` and indexed arrays, for example `filter[country][in][0]=US&filter[country][in][1]=GB&filter[customAttribute:towel][nin][0]=forgotten`.

Keys are dimension `id` values from [List Dimensions](/data/reference/optimize/list-dimensions), and values are raw `value` values from [List Dimension Values](/data/reference/optimize/list-dimension-values). Separate dimensions combine with AND. Values within one dimension combine with OR. A filter can name at most 20 dimensions, with at most 50 values per operator and 500 values in total.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Optimize Optimizations Goals
<details><summary><code>client.optimize.optimizations.goals.<a href="src/webflow/optimize/optimizations/goals/client.py">list</a>(...) -> OptimizationGoalsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists an optimization's goals in two lists. `goals` holds the goals of the interval that contains the requested date range, as they were when it started, with its target goals marked. `currentGoals` holds the optimization's goals as they're set up now, with where each comes from. Use a `goalId` from either list to choose the goal a report measures.

<Warning title="Optimize required">This endpoint requires a Webflow site with the Optimize add-on, or a non-Webflow site that uses Optimize.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Optimize request in flight at a time, across all Optimize endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.optimize.optimizations.goals.list(
    optimize_id="117420042",
    optimization_id="417200971",
    interval_start=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    interval_end=datetime.datetime.fromisoformat("2026-09-15T00:00:00+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**optimize_id:** `str` — The Optimize ID, from [List Optimize IDs](/data/reference/optimize/list-optimize-ids).
    
</dd>
</dl>

<dl>
<dd>

**optimization_id:** `str` — The optimization ID, from [List Optimizations](/data/reference/optimize/list-optimizations).
    
</dd>
</dl>

<dl>
<dd>

**interval_start:** `datetime.datetime` — Start of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional. The date range must fall within a single interval of the optimization. A range that crosses from one interval into the next is rejected. Use an interval's `start` and `end` from [List Optimizations](/data/reference/optimize/list-optimizations). Unlike the report endpoints, this endpoint has no 18-month limit.
    
</dd>
</dl>

<dl>
<dd>

**interval_end:** `datetime.datetime` — End of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-15T00:00:00Z`, and later than `intervalStart`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Optimize Optimizations Dimensions
<details><summary><code>client.optimize.optimizations.dimensions.<a href="src/webflow/optimize/optimizations/dimensions/client.py">list</a>(...) -> OptimizationDimensionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the dimensions you can group or filter an optimization's reports by, for a date range within one interval. Use a dimension's `id` in `groupBy`, in `filter`, or to list its values.

<Warning title="Optimize required">This endpoint requires a Webflow site with the Optimize add-on, or a non-Webflow site that uses Optimize.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Optimize request in flight at a time, across all Optimize endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.optimize.optimizations.dimensions.list(
    optimize_id="117420042",
    optimization_id="417200971",
    interval_start=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    interval_end=datetime.datetime.fromisoformat("2026-09-15T00:00:00+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**optimize_id:** `str` — The Optimize ID, from [List Optimize IDs](/data/reference/optimize/list-optimize-ids).
    
</dd>
</dl>

<dl>
<dd>

**optimization_id:** `str` — The optimization ID, from [List Optimizations](/data/reference/optimize/list-optimizations).
    
</dd>
</dl>

<dl>
<dd>

**interval_start:** `datetime.datetime` — Start of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional. The date range must fall within a single interval of the optimization. A range that crosses from one interval into the next is rejected. Use an interval's `start` and `end` from [List Optimizations](/data/reference/optimize/list-optimizations). Can't be earlier than 18 months ago.
    
</dd>
</dl>

<dl>
<dd>

**interval_end:** `datetime.datetime` — End of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-15T00:00:00Z`, and later than `intervalStart`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.optimize.optimizations.dimensions.<a href="src/webflow/optimize/optimizations/dimensions/client.py">list_values</a>(...) -> OptimizationDimensionValuesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the values seen for one dimension over a date range within one interval, with how often each appeared. Use a `value` in `filter` to narrow a report.

Values are sorted by `eventCount`, highest first. To get the next page, pass `nextCursor` as `cursor`. Counts can change between requests, so a value can move to a different page while you page through the list.

<Warning title="Optimize required">This endpoint requires a Webflow site with the Optimize add-on, or a non-Webflow site that uses Optimize.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one Optimize request in flight at a time, across all Optimize endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.optimize.optimizations.dimensions.list_values(
    optimize_id="117420042",
    optimization_id="417200971",
    dimension_id="country",
    interval_start=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    interval_end=datetime.datetime.fromisoformat("2026-09-15T00:00:00+00:00"),
    page_size=1,
    cursor="ZmpvcmRz",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**optimize_id:** `str` — The Optimize ID, from [List Optimize IDs](/data/reference/optimize/list-optimize-ids).
    
</dd>
</dl>

<dl>
<dd>

**optimization_id:** `str` — The optimization ID, from [List Optimizations](/data/reference/optimize/list-optimizations).
    
</dd>
</dl>

<dl>
<dd>

**dimension_id:** `str` — The dimension `id`, from [List Dimensions](/data/reference/optimize/list-dimensions). URL-encode it, because dimension IDs can contain `:`, `.`, and spaces. Unlike `groupBy`, this accepts `urlParameter`.
    
</dd>
</dl>

<dl>
<dd>

**interval_start:** `datetime.datetime` — Start of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional. The date range must fall within a single interval of the optimization. A range that crosses from one interval into the next is rejected. Use an interval's `start` and `end` from [List Optimizations](/data/reference/optimize/list-optimizations). Can't be earlier than 18 months ago.
    
</dd>
</dl>

<dl>
<dd>

**interval_end:** `datetime.datetime` — End of the date range. Must be a UTC timestamp ending in `Z`, such as `2026-09-15T00:00:00Z`, and later than `intervalStart`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[OptimizeFilter]` 

Narrow the results to visitors who match dimension values. Use bracket notation with `in` or `nin` and indexed arrays, for example `filter[country][in][0]=US&filter[country][in][1]=GB&filter[customAttribute:towel][nin][0]=forgotten`.

Keys are dimension `id` values from [List Dimensions](/data/reference/optimize/list-dimensions), and values are raw `value` values from [List Dimension Values](/data/reference/optimize/list-dimension-values). Separate dimensions combine with AND. Values within one dimension combine with OR. A filter can name at most 20 dimensions, with at most 50 values per operator and 500 values in total.
    
</dd>
</dl>

<dl>
<dd>

**page_size:** `typing.Optional[int]` — The maximum number of results to return. Defaults to `100`, up to `200`.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The `nextCursor` from a previous response, to get the next page. Send the same dimension, `intervalStart`, `intervalEnd`, and `filter` as the original request. Note that `pageSize` can differ between requests.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Pages Scripts
<details><summary><code>client.pages.scripts.<a href="src/webflow/pages/scripts/client.py">get_custom_code</a>(...) -> ScriptApplyList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all scripts applied to a page.

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.pages.scripts.get_custom_code(
    page_id="63c720f9347c2139b248e552",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page_id:** `str` — Unique identifier for a Page
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pages.scripts.<a href="src/webflow/pages/scripts/client.py">upsert_custom_code</a>(...) -> ScriptApplyList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Apply registered scripts to a page. If you have multiple scripts your App needs to apply or maintain on a page, ensure they are always included in the request body for this endpoint. To remove individual scripts, simply call this endpoint without the script in the request body.

<Note title="Script Registration">
  To apply a script to a page, the script must first be registered to a Site via the [Register Script](/data/reference/custom-code/custom-code/register-hosted) endpoints. Once registered, the script can be applied to a Site or Page using the appropriate endpoints. See the documentation on [working with Custom Code](/data/docs/custom-code) for more information.
</Note>

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, ScriptApply
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.pages.scripts.upsert_custom_code(
    page_id="63c720f9347c2139b248e552",
    scripts=[
        ScriptApply(
            id="cms_slider",
            location="header",
            version="1.0.0",
            attributes={
                "my-attribute": "some-value"
            },
        ),
        ScriptApply(
            id="alert",
            location="header",
            version="0.0.1",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page_id:** `str` — Unique identifier for a Page
    
</dd>
</dl>

<dl>
<dd>

**request:** `ScriptApplyList` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.pages.scripts.<a href="src/webflow/pages/scripts/client.py">delete_custom_code</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove all scripts from a page applied by the App. This endpoint will not remove scripts from the site's registered scripts.

To remove individual scripts applied by the App, use the [Add/Update Custom Code](/data/reference/custom-code/custom-code-pages/upsert-custom-code) endpoint.

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.pages.scripts.delete_custom_code(
    page_id="63c720f9347c2139b248e552",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page_id:** `str` — Unique identifier for a Page
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Redirects
<details><summary><code>client.sites.redirects.<a href="src/webflow/sites/redirects/client.py">list</a>(...) -> Redirects</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetch a list of all 301 redirect rules configured for a specific site.

Use this endpoint to review, audit, or manage the redirection rules that control how traffic is rerouted on your site.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.redirects.list(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.redirects.<a href="src/webflow/sites/redirects/client.py">create</a>(...) -> Redirect</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add a new 301 redirection rule to a site.

This endpoint allows you to define a source path (`fromUrl`) and its corresponding destination path (`toUrl`), which will dictate how traffic is rerouted on your site. This is useful for managing site changes, restructuring URLs, or handling outdated links.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.redirects.create(
    site_id="580e63e98c9a982ac9b8b741",
    id="42e1a2b7aa1a13f768a0042a",
    from_url="/mostly-harmless",
    to_url="/earth",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `Redirect` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.redirects.<a href="src/webflow/sites/redirects/client.py">delete</a>(...) -> Redirects</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a 301 redirection rule from a site.

This is useful for cleaning up outdated or unnecessary redirects, ensuring that your site's routing behavior remains efficient and up-to-date.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.redirects.delete(
    site_id="580e63e98c9a982ac9b8b741",
    redirect_id="66c4cb9a20cac35ed19500e6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**redirect_id:** `str` — Unique identifier site redirect
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.redirects.<a href="src/webflow/sites/redirects/client.py">update</a>(...) -> Redirect</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a 301 redirection rule from a site.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.redirects.update(
    site_id="580e63e98c9a982ac9b8b741",
    redirect_id="66c4cb9a20cac35ed19500e6",
    id="42e1a2b7aa1a13f768a0042a",
    from_url="/mostly-harmless",
    to_url="/earth",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**redirect_id:** `str` — Unique identifier site redirect
    
</dd>
</dl>

<dl>
<dd>

**request:** `Redirect` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Plans
<details><summary><code>client.sites.plans.<a href="src/webflow/sites/plans/client.py">get_site_plan</a>(...) -> SitePlan</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get site plan details for the specified Site. For sites on an Enterprise plan, the response includes the site's add-ons.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `sites:read` or `site_plans:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.plans.get_site_plan(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.plans.<a href="src/webflow/sites/plans/client.py">create_site_plan</a>(...) -> EnterpriseSitePlan</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upgrade a Starter site to its workspace's Enterprise plan, and optionally attach add-ons. The Enterprise plan is derived from the workspace's contract and uses the workspace's pooled site and add-on quota.

The site's usage can't exceed the plan allowance plus the add-ons in the request. Send enough `LOCALES`, `CMS_ITEM_PACKS`, and `AEO_PROMPTS` add-ons to cover the site's secondary locales, CMS items, and AEO prompts. If the usage is higher, the request fails with a `400` error. The `details` array states how many add-on units the site needs.

If the site is already on the workspace's Enterprise plan with the same add-ons, the request succeeds without changes. To change the add-ons of a provisioned site, use [Update Site Add-ons](/data/reference/enterprise/workspace-management/update-site-addons).

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace with Enterprise self-provisioning enabled.</Warning>

Required scope | `site_plans:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.plans.create_site_plan(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**addons:** `typing.Optional[typing.List[SiteAddon]]` — Add-ons to attach to the site. Each add-on type may appear at most once.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.plans.<a href="src/webflow/sites/plans/client.py">cancel_site_plan</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a site's Enterprise plan immediately and move the site back to Starter. This frees the site's slot in the workspace's Enterprise site quota.

The cancel unpublishes the site. It removes the site's add-ons and returns their quantities to the workspace pools. It also archives the site's AEO prompts and turns off data tracking. CMS items and secondary locales are not deleted.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace with Enterprise self-provisioning enabled.</Warning>

Required scope | `site_plans:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.plans.cancel_site_plan(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.plans.<a href="src/webflow/sites/plans/client.py">update_site_addons</a>(...) -> EnterpriseSitePlan</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Attach add-ons to a site on an Enterprise plan, or change their quantity. Add-ons not listed in the request stay unchanged. To decrease an add-on, send the new quantity. To remove an add-on, send a quantity of `0`.

A decrease fails with a `400` error if the site's secondary locales, CMS items, or AEO prompts exceed the new limit. Removing `ANALYZE` or `OPTIMIZE` fails with a `400` error while data tracking is on. Add-ons that are automatically bundled with the site plan (such as Analyze or Optimize for Enterprise Plus sites) cannot be removed or decreased.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace with Enterprise self-provisioning enabled.</Warning>

Required scope | `site_plans:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, SiteAddon
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.plans.update_site_addons(
    site_id="580e63e98c9a982ac9b8b741",
    addons=[
        SiteAddon(
            type="AEO_PROMPTS",
            quantity=100,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**addons:** `typing.List[SiteAddon]` — Add-ons to attach or change. Add-ons not listed stay unchanged. Each add-on type may appear at most once.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites RobotsTxt
<details><summary><code>client.sites.robots_txt.<a href="src/webflow/sites/robots_txt/client.py">get</a>(...) -> Robots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the robots.txt configuration for various user agents.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `site_config:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.robots_txt.get(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.robots_txt.<a href="src/webflow/sites/robots_txt/client.py">put</a>(...) -> Robots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace the `robots.txt` configuration for various user agents.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `site_config:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, RobotsRulesItem
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.robots_txt.put(
    site_id="580e63e98c9a982ac9b8b741",
    rules=[
        RobotsRulesItem(
            user_agent="googlebot",
            allows=[
                "/public"
            ],
            disallows=[
                "/vogon-poetry",
                "/total-perspective-vortex"
            ],
        )
    ],
    sitemap="https://heartofgold.ship/sitemap.xml",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `Robots` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.robots_txt.<a href="src/webflow/sites/robots_txt/client.py">delete</a>(...) -> Robots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove specific rules for a user-agent in your `robots.txt` file. To delete all rules for a user-agent, provide an empty rule set. This will remove the user-agent's entry entirely, leaving it subject to your site's default crawling behavior.

**Note:** Deleting a user-agent with no rules will make the user-agent's access unrestricted unless other directives apply.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `site_config:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, RobotsRulesItem
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.robots_txt.delete(
    site_id="580e63e98c9a982ac9b8b741",
    rules=[
        RobotsRulesItem(
            user_agent="*",
            allows=[
                "/public"
            ],
            disallows=[
                "/bubbles"
            ],
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `Robots` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.robots_txt.<a href="src/webflow/sites/robots_txt/client.py">patch</a>(...) -> Robots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the `robots.txt` configuration for various user agents.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `site_config:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, RobotsRulesItem
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.robots_txt.patch(
    site_id="580e63e98c9a982ac9b8b741",
    rules=[
        RobotsRulesItem(
            user_agent="googlebot",
            allows=[
                "/public"
            ],
            disallows=[
                "/vogon-poetry",
                "/total-perspective-vortex"
            ],
        )
    ],
    sitemap="https://heartofgold.ship/sitemap.xml",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `Robots` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites WellKnown
<details><summary><code>client.sites.well_known.<a href="src/webflow/sites/well_known/client.py">put</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload a supported well-known file to a site.

The current restrictions on well-known files are as follows:
  - Each file must be smaller than 100kb
  - Less than 30 total files
  - Have one of the following file extensions (or no extension): `.txt`, `.json`, `.noext`

  <Note title=".noext">
    `.noext` is a special file extension that removes other extensions. For example, `apple-app-site-association.noext.txt` will be uploaded as `apple-app-site-association`. Use this extension for tools that have trouble uploading extensionless files.
  </Note>

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `site_config:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.well_known.put(
    site_id="580e63e98c9a982ac9b8b741",
    file_name="apple-app-site-association.txt",
    file_data="{\n  \"applinks\": {\n    \"apps\": [],\n    \"details\": [\n  {\n    \"appID\": \"ABCDE12345.com.example.app\",\n    \"paths\": [ \"/*\", \"/some/path/*\" ]\n      }\n    ]\n  }\n}\n",
    content_type="application/json",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**file_name:** `str` — The name of the file
    
</dd>
</dl>

<dl>
<dd>

**file_data:** `str` — The contents of the file
    
</dd>
</dl>

<dl>
<dd>

**content_type:** `typing.Optional[WellKnownFileContentType]` — The content type of the file. Defaults to application/json
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.well_known.<a href="src/webflow/sites/well_known/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete existing well-known files from a site.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `site_config:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.well_known.delete(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**file_names:** `typing.Optional[typing.List[str]]` — A list of file names to delete
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites GoogleTag
<details><summary><code>client.sites.google_tag.<a href="src/webflow/sites/google_tag/client.py">list</a>(...) -> GoogleTagIds</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all Google Tag IDs configured for a site, sorted by order.

Required scope: `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.google_tag.list(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.google_tag.<a href="src/webflow/sites/google_tag/client.py">delete_all</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete all Google Tag IDs from a site.

Required scope: `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.google_tag.delete_all(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.google_tag.<a href="src/webflow/sites/google_tag/client.py">upsert</a>(...) -> GoogleTagIds</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add or update Google Tag IDs for a site. Existing tags not referenced in the request are preserved. A site may have a maximum of 25 tags total.

`order` is optional on input — it is auto-assigned for new tags and returned on all tags in the response.

Required scope: `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, GoogleTagId
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.google_tag.upsert(
    site_id="580e63e98c9a982ac9b8b741",
    google_tag_ids=[
        GoogleTagId(
            order=0,
            display_name="Main Analytics Tag",
            tag_id="G-1234567890",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `GoogleTagIds` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.google_tag.<a href="src/webflow/sites/google_tag/client.py">delete</a>(...) -> GoogleTagIds</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a single Google Tag ID from a site. The `order` values of the remaining tags are renormalized after deletion.

Required scope: `sites:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.google_tag.delete(
    site_id="580e63e98c9a982ac9b8b741",
    tag_id="G-XXXXXXXXXX",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**tag_id:** `str` — The Google Tag ID (e.g. G-XXXXXXXXXX)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Members
<details><summary><code>client.sites.members.<a href="src/webflow/sites/members/client.py">list_members</a>(...) -> SiteMembersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the members of a site and the role each holds.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `site_access:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.members.list_members(
    site_id="580e63e98c9a982ac9b8b741",
    limit=1,
    email="email",
    cursor="cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to return. Defaults to `50`, up to a maximum of `100`.
    
</dd>
</dl>

<dl>
<dd>

**email:** `typing.Optional[str]` — Filter to the Site Member with this email address
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Cursor returned in `pagination.nextCursor` of the previous response
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.members.<a href="src/webflow/sites/members/client.py">add_member</a>(...) -> SiteMember</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Grant a workspace member access to a site, named by `email` or `memberId`.

This creates access — it does not change an existing grant. A member who already has access to this site is refused with `member_already_has_access`; use `PATCH` to change their Site Role instead.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `site_access:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.members.add_member(
    site_id="580e63e98c9a982ac9b8b741",
    email="waylon.dalton@example.com",
    site_role="designer",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**site_role:** `GrantSiteMemberRequestBodySiteRole` — The Site Role to grant
    
</dd>
</dl>

<dl>
<dd>

**email:** `typing.Optional[str]` — Email address of the Workspace Member to grant access to. Provide either `email` or `memberId`, not both.
    
</dd>
</dl>

<dl>
<dd>

**member_id:** `typing.Optional[str]` — ID of the Workspace Member to grant access to. Provide either `email` or `memberId`, not both.
    
</dd>
</dl>

<dl>
<dd>

**site_role_id:** `typing.Optional[str]` — ID of the custom Site Role to grant. Required when `siteRole` is `custom`, and rejected with any other `siteRole`. Rejected if the id doesn't name a custom Site Role belonging to this workspace.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.members.<a href="src/webflow/sites/members/client.py">remove_member_by_email</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a member's access to a site, identifying them by email address.

Idempotent on a member who already holds no access to this site — nothing is revoked and this reports success. Not idempotent on someone who isn't a workspace member at all, which returns a `404`.

Equivalent to [Revoke Site Access](/data/reference/enterprise/site-access/remove-member), which identifies the member by ID instead.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `site_access:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.members.remove_member_by_email(
    site_id="580e63e98c9a982ac9b8b741",
    email="email",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**email:** `str` — Email address of the Site Member to revoke access from
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.members.<a href="src/webflow/sites/members/client.py">update_member_role_by_email</a>(...) -> SiteMember</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a site member's role, identifying them by email address.

On a site with Site-specific access enabled, the member must already hold access to this site — grant it first with `POST`. On a site open to the whole workspace, this call sets a per-site role for the first time.

Equivalent to [Update Site Member Role](/data/reference/enterprise/site-access/update-member-role), which identifies the member by ID instead.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `site_access:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.members.update_member_role_by_email(
    site_id="580e63e98c9a982ac9b8b741",
    email="email",
    site_role="content_editor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**email:** `str` — Email address of the Site Member whose role to change
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdateSiteMemberRoleRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.members.<a href="src/webflow/sites/members/client.py">remove_member</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a member's access to a site.

Idempotent on a member who already holds no access to this site — nothing is revoked and this reports success. Not idempotent on someone who isn't a workspace member at all, which returns a `404`.

To revoke by email address instead of by ID, see [Revoke Site Access (by email)](/data/reference/enterprise/site-access/remove-member-by-email).

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `site_access:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.members.remove_member(
    site_id="580e63e98c9a982ac9b8b741",
    member_id="62fa5e47f6b8256f4641c5bd",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**member_id:** `str` — Unique identifier for a Member
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.members.<a href="src/webflow/sites/members/client.py">update_member_role</a>(...) -> SiteMember</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a site member's role.

On a site with Site-specific access enabled, the member must already hold access to this site — grant it first with `POST`. On a site open to the whole workspace, this call sets a per-site role for the first time.

To update by email address instead of by ID, see [Update Site Member Role (by email)](/data/reference/enterprise/site-access/update-member-role-by-email).

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `site_access:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.members.update_member_role(
    site_id="580e63e98c9a982ac9b8b741",
    member_id="62fa5e47f6b8256f4641c5bd",
    site_role="content_editor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**member_id:** `str` — Unique identifier for a Member
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdateSiteMemberRoleRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites ActivityLogs
<details><summary><code>client.sites.activity_logs.<a href="src/webflow/sites/activity_logs/client.py">list</a>(...) -> SiteActivityLogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve Activity Logs for a specific Site.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope: `site_activity:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.activity_logs.list(
    site_id="580e63e98c9a982ac9b8b741",
    limit=1,
    offset=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Backups
<details><summary><code>client.sites.backups.<a href="src/webflow/sites/backups/client.py">list</a>(...) -> ListSiteBackupsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the site's backups, newest first. Includes backups taken in the Designer and automatic backups, not only those created through the API.

`limit` defaults to 25, up to a maximum of 100.

Required scope | `backups:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.backups.list(
    site_id="580e63e98c9a982ac9b8b741",
    limit=1,
    offset=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.backups.<a href="src/webflow/sites/backups/client.py">create</a>(...) -> CreateSiteBackupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start a backup of the site.

Backups run asynchronously. Poll [Get Backup Task](/data/reference/site-backups/get-task) with the returned `taskId` until `status` is `finished`, then read the new backup's ID from `backup.id`.

If a backup started through the API is already running for the site, the response is that backup's task with `alreadyInProgress: true`, and the `description` you sent isn't used.

Required scope | `backups:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.backups.create(
    site_id="580e63e98c9a982ac9b8b741",
    description="Before the homepage redesign",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Label for the backup, shown in the backups list. Defaults to `API backup`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.backups.<a href="src/webflow/sites/backups/client.py">get_task</a>(...) -> SiteBackupTask</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the status of a backup started with [Create Backup](/data/reference/site-backups/create).

`status` is `queued`, `started`, `finished`, or `failed`. A finished task includes the new backup in `backup`. A failed task includes `error`.

Required scope | `backups:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.backups.get_task(
    site_id="580e63e98c9a982ac9b8b741",
    task_id="4b6c1c9e-2f0a-4d5e-9b7a-1f2e3d4c5b6a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**task_id:** `str` — Unique identifier for a backup task, from Create Backup
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.backups.<a href="src/webflow/sites/backups/client.py">get</a>(...) -> SiteBackupDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get one of the site's backups, with counts of what it contains.

Required scope | `backups:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.backups.get(
    site_id="580e63e98c9a982ac9b8b741",
    backup_id="6b0f2a1c9d8e7f6a5b4c3d2e",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**backup_id:** `str` — Unique identifier for a site backup
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.backups.<a href="src/webflow/sites/backups/client.py">restore</a>(...) -> RestoreSiteBackupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Restore the site from one of its backups.

<Warning title="Rewrites the whole site">A restore replaces the site's pages, styles, components, and CMS content with the backup's. Webflow locks the site until the restore finishes. Ecommerce checkout settings are kept, and inventory is restored from the backup.</Warning>

Before it restores, Webflow takes a backup of the current site. Poll [Get Restore Task](/data/reference/site-backups/get-restore-task) with the returned `taskId`. Once that backup is taken, the task includes its ID as `preRestoreBackupId`. To undo the restore, restore that backup.

Restores need a token authorized by a user, such as an OAuth app token. Site and workspace API tokens can't restore.

Required scope | `backups:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.backups.restore(
    site_id="580e63e98c9a982ac9b8b741",
    backup_id="6b0f2a1c9d8e7f6a5b4c3d2e",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**backup_id:** `str` — Unique identifier for a site backup
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.backups.<a href="src/webflow/sites/backups/client.py">get_restore_task</a>(...) -> SiteRestoreTask</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the status of a restore started with [Restore Backup](/data/reference/site-backups/restore).

`status` is `queued`, `started`, `finished`, or `failed`. Once the pre-restore backup is taken, the task includes `preRestoreBackupId`; restore it to undo the restore. A failed task includes `error`.

Required scope | `backups:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.backups.get_restore_task(
    site_id="580e63e98c9a982ac9b8b741",
    task_id="9c8b7a6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**task_id:** `str` — Unique identifier for a restore task, from Restore Backup
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Comments
<details><summary><code>client.sites.comments.<a href="src/webflow/sites/comments/client.py">list_comment_threads</a>(...) -> CommentThreadList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all comment threads for a site.

<Note title="Timing of comment threads">
  There may be a delay of up to 5 minutes before new comments appear in the system.
</Note>

Required scope | `comments:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.comments.list_comment_threads(
    site_id="580e63e98c9a982ac9b8b741",
    locale_id="65427cf400e02b306eaa04a0",
    offset=1,
    limit=1,
    sort_by="createdOn",
    sort_order="asc",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[CommentsListCommentThreadsRequestSortBy]` — Sort results by the provided value. Only allowed when sortOrder is provided.
    
</dd>
</dl>

<dl>
<dd>

**sort_order:** `typing.Optional[CommentsListCommentThreadsRequestSortOrder]` — Sorts the results by asc or desc
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.comments.<a href="src/webflow/sites/comments/client.py">get_comment_thread</a>(...) -> CommentThread</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get details of a specific comment thread.

  <Note title="Timing of comment threads">
    There may be a delay of up to 5 minutes before new comments appear in the system.
  </Note>

Required scope | `comments:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.comments.get_comment_thread(
    site_id="580e63e98c9a982ac9b8b741",
    comment_thread_id="580e63e98c9a982ac9b8b741",
    locale_id="65427cf400e02b306eaa04a0",
    offset=1,
    limit=1,
    sort_by="createdOn",
    sort_order="asc",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**comment_thread_id:** `str` — Unique identifier for a Comment Thread
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[CommentsGetCommentThreadRequestSortBy]` — Sort results by the provided value. Only allowed when sortOrder is provided.
    
</dd>
</dl>

<dl>
<dd>

**sort_order:** `typing.Optional[CommentsGetCommentThreadRequestSortOrder]` — Sorts the results by asc or desc
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.comments.<a href="src/webflow/sites/comments/client.py">resolve_comment_thread</a>(...) -> CommentThread</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resolve or unresolve a comment thread.

<Note>
  This endpoint is rate limited to 60 requests per minute per site.
</Note>

Required scope | `comments:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.comments.resolve_comment_thread(
    site_id="580e63e98c9a982ac9b8b741",
    comment_thread_id="580e63e98c9a982ac9b8b741",
    resolved=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**comment_thread_id:** `str` — Unique identifier for a Comment Thread
    
</dd>
</dl>

<dl>
<dd>

**resolved:** `bool` — Set to `true` to resolve the thread, or `false` to unresolve it
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.comments.<a href="src/webflow/sites/comments/client.py">list_comment_replies</a>(...) -> CommentReplyList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all replies to a specific comment thread.

<Note title="Timing of comment threads">
  There may be a delay of up to 5 minutes before new comments appear in the system.
</Note>

Required scope | `comments:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.comments.list_comment_replies(
    site_id="580e63e98c9a982ac9b8b741",
    comment_thread_id="580e63e98c9a982ac9b8b741",
    locale_id="65427cf400e02b306eaa04a0",
    offset=1,
    limit=1,
    sort_by="createdOn",
    sort_order="asc",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**comment_thread_id:** `str` — Unique identifier for a Comment Thread
    
</dd>
</dl>

<dl>
<dd>

**locale_id:** `typing.Optional[str]` 

Unique identifier for a specific Locale.

[Learn more about localization.](/data/v2.0.0/docs/working-with-localization)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[CommentsListCommentRepliesRequestSortBy]` — Sort results by the provided value. Only allowed when sortOrder is provided.
    
</dd>
</dl>

<dl>
<dd>

**sort_order:** `typing.Optional[CommentsListCommentRepliesRequestSortOrder]` — Sorts the results by asc or desc
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.comments.<a href="src/webflow/sites/comments/client.py">create_comment_reply</a>(...) -> CommentReply</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a reply to an existing comment thread.

The reply author is always the user who authorized the OAuth token.
To @mention a user in the reply, include their user ID in double square brackets in the `content` field, as in `[[userId]]`.

<Note>
  The `comment_created` webhook fires automatically when a reply is created.
</Note>

Required scope | `comments:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.comments.create_comment_reply(
    site_id="580e63e98c9a982ac9b8b741",
    comment_thread_id="580e63e98c9a982ac9b8b741",
    content="Thanks for the feedback [[6287ec36a841b25637c663df]]!",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**comment_thread_id:** `str` — Unique identifier for a Comment Thread
    
</dd>
</dl>

<dl>
<dd>

**content:** `str` — The text content of the reply. To @mention a user, include their user ID in double square brackets, as in `[[userId]]`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Libraries
<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">list</a>(...) -> ListLibrariesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the shared libraries of the site's workspace that the site can install, each at its latest version.

Each `id` is the latest version ID, which [Install Library](/data/reference/libraries/install) takes. To find updates, compare with [List Installed Libraries](/data/reference/libraries/list-installed) by `profileId`.

Requires permission to add library components or manage libraries on the site.

Required scope | `libraries:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.list(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">list_installed</a>(...) -> ListLibrariesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the shared libraries installed on the site, each at its installed version.

Each `id` is the installed version ID, which [Uninstall Library](/data/reference/libraries/uninstall) takes. A library with `status` `ARCHIVED` was unshared by its source site.

Requires permission to add library components or manage libraries on the site.

Required scope | `libraries:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.list_installed(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">install</a>(...) -> LibraryTaskAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Install a shared library on the site, or update an installed library. Pass the latest version ID from [List Libraries](/data/reference/libraries/list) as `library_id`.

An update replaces the site's library components with the new version, except the ones in `componentsToDetach`. To preview the changes first, use [Start Library Install Changelog](/data/reference/libraries/start-install-changelog).

The install runs in the background. Poll [Get Library Install Status](/data/reference/libraries/get-install-status) until `status` is `finished` or `failed`.

Requires permission to manage libraries on the site.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.install(
    site_id="580e63e98c9a982ac9b8b741",
    library_id="6a1f0c2e8b3d4a5f6e7d8c9b",
    acknowledge_not_cloneable=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**library_id:** `str` — Unique identifier for a library version (the `id` from List Libraries or List Installed Libraries)
    
</dd>
</dl>

<dl>
<dd>

**acknowledge_not_cloneable:** `typing.Optional[bool]` — Installing a library makes a cloneable site non-cloneable. On a first install on a cloneable site, set this to `true` to continue.
    
</dd>
</dl>

<dl>
<dd>

**should_activate_tag_styles:** `typing.Optional[bool]` — Whether to apply the library's tag styles to the site. On a first install, the default is `true` when the library has tag styles and the site has none.
    
</dd>
</dl>

<dl>
<dd>

**components_to_detach:** `typing.Optional[typing.List[str]]` — On an update, library components to keep as local copies instead of updating. Use the component ID from the component's origin, not an ObjectId.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get_install_status</a>(...) -> LibraryTaskStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the status of the latest install or update of the library on the site: `pending`, `finished`, or `failed` with an error message.

Returns 404 when the site has no install of this library. Statuses expire after 24 hours.

Requires permission to manage libraries on the site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get_install_status(
    site_id="580e63e98c9a982ac9b8b741",
    library_id="6a1f0c2e8b3d4a5f6e7d8c9b",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**library_id:** `str` — Unique identifier for a library version (the `id` from List Libraries or List Installed Libraries)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">uninstall</a>(...) -> LibraryTaskAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uninstall a shared library from the site. Pass the installed version ID from [List Installed Libraries](/data/reference/libraries/list-installed) as `library_id`. You can also uninstall a library that its source site unshared.

The uninstall runs in the background. Poll [Get Library Uninstall Status](/data/reference/libraries/get-uninstall-status) until `status` is `finished` or `failed`.

Requires permission to manage libraries on the site.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.uninstall(
    site_id="580e63e98c9a982ac9b8b741",
    library_id="6a1f0c2e8b3d4a5f6e7d8c9b",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**library_id:** `str` — Unique identifier for a library version (the `id` from List Libraries or List Installed Libraries)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get_uninstall_status</a>(...) -> LibraryTaskStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the status of the latest uninstall of the library from the site: `pending`, `finished`, or `failed` with an error message.

Returns 404 when the site has no uninstall of this library. Statuses expire after 24 hours.

Requires permission to manage libraries on the site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get_uninstall_status(
    site_id="580e63e98c9a982ac9b8b741",
    library_id="6a1f0c2e8b3d4a5f6e7d8c9b",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**library_id:** `str` — Unique identifier for a library version (the `id` from List Libraries or List Installed Libraries)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">start_install_changelog</a>(...) -> LibraryTaskAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start collecting what installing or updating to the library's latest version brings to the site. Pass the latest version ID from [List Libraries](/data/reference/libraries/list) as `library_id`. An older version ID returns **409**, and a version the site already installed returns **400**.

Collection runs in the background. Poll [Get Library Install Changelog Status](/data/reference/libraries/get-install-changelog-status) until `status` is `finished` or `failed`. A collection that is still running is reused.

Requires permission to manage libraries on the site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.start_install_changelog(
    site_id="580e63e98c9a982ac9b8b741",
    library_id="6a1f0c2e8b3d4a5f6e7d8c9b",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**library_id:** `str` — Unique identifier for a library version (the `id` from List Libraries or List Installed Libraries)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get_install_changelog_status</a>(...) -> LibraryInstallChangelogStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get what installing or updating to the library's latest version brings to the site, once the collection finishes.

The result also tells you how to call [Install Library](/data/reference/libraries/install): whether it needs `acknowledgeNotCloneable`, and the default for `shouldActivateTagStyles`.

Returns 404 when the site has no changelog of this library. Changelogs expire after 24 hours.

Requires permission to manage libraries on the site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get_install_changelog_status(
    site_id="580e63e98c9a982ac9b8b741",
    library_id="6a1f0c2e8b3d4a5f6e7d8c9b",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**library_id:** `str` — Unique identifier for a library version (the `id` from List Libraries or List Installed Libraries)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">import</a>(...) -> LibraryTaskAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Copy components and assets from the site's installed libraries into the site. Components come with their classes, interactions, and assets.

Pass library IDs in the format `library:<libraryId>:<resourceId>`, from 1 to 100 in `components` and `assets` together. If the site already has a copy of a resource, the import returns that copy. The import is all-or-nothing: when one ID fails, the import adds nothing.

The import runs in the background. Poll [Get Library Import Status](/data/reference/libraries/get-import-status) until `status` is `finished` or `failed`. A finished status lists the site's copy of each resource.

Requires permission to add library components. To import only assets, permission to manage libraries is also enough.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.import_(
    site_id="580e63e98c9a982ac9b8b741",
    components=[
        "library:6a1f0c2e8b3d4a5f6e7d8c9a:7c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f"
    ],
    assets=[
        "library:6a1f0c2e8b3d4a5f6e7d8c9a:6a1f0c2e8b3d4a5f6e7d8c22"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**components:** `typing.Optional[typing.List[str]]` — Library component IDs, in the format `library:<libraryId>:<componentId>`.
    
</dd>
</dl>

<dl>
<dd>

**assets:** `typing.Optional[typing.List[str]]` — Library asset IDs, in the format `library:<libraryId>:<assetId>`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get_import_status</a>(...) -> LibraryImportStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the status of the site's latest library import: `pending`, `finished`, or `failed` with an error message.

A finished import lists, in request order, each library ID with the ID of the site's copy. Use `localComponentId` to insert the component on a page.

Returns 404 when the site has no import. Statuses expire after 24 hours.

Requires permission to add library components or manage libraries on the site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get_import_status(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get_tag_styles</a>(...) -> ListLibraryTagStylesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the installed libraries that have tag styles, highest priority first, as the Designer's tag styles panel orders them. When two active libraries style the same tag, the higher one wins.

Each `id` is the installed version ID. `active` says whether the library's tag styles apply to the site. A library with no stored setting is active and last.

Requires permission to add library components or manage libraries on the site.

Required scope | `libraries:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get_tag_styles(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">update_tag_styles</a>(...) -> ListLibraryTagStylesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reorder the site's library tag styles and turn them on or off. Send every library that [Get Library Tag Styles](/data/reference/libraries/get-tag-styles) returns, highest priority first, each with its active or inactive status. To change one library, read the list, change that entry, and send the whole list.

This endpoint is synchronous. It returns the new order, as Get Library Tag Styles does. While a library installs or uninstalls on the site, it returns **409**.

Requires permission to update the site, as the Designer's tag styles panel does.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
from webflow.sites.libraries import UpdateLibraryTagStylesRequestLibrariesItem

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.update_tag_styles(
    site_id="580e63e98c9a982ac9b8b741",
    libraries=[
        UpdateLibraryTagStylesRequestLibrariesItem(
            id="6a1f0c2e8b3d4a5f6e7d8c9a",
            active=True,
        ),
        UpdateLibraryTagStylesRequestLibrariesItem(
            id="6a1f0c2e8b3d4a5f6e7d8c55",
            active=False,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**libraries:** `typing.List[UpdateLibraryTagStylesRequestLibrariesItem]` — Every library that Get Library Tag Styles returns, highest priority first.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get</a>(...) -> Library</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the library this site shares, at its latest version. A library with `status` `ARCHIVED` is unshared.

Returns 404 when the site never shared a library.

Requires permission to manage libraries on the site.

Required scope | `libraries:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">update</a>(...) -> Library</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Unshare this site's library, share an unshared library again, or turn automatic installs on or off. To share a new version, use [Share Library](/data/reference/libraries/share).

This endpoint is synchronous. It returns the updated library, as [Get Site Library](/data/reference/libraries/get-site-library) does.

`shared` requires permission to manage libraries on the site. `autoInstall` requires permission to manage libraries in the workspace.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.update(
    site_id="580e63e98c9a982ac9b8b741",
    auto_install=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdateLibrarySettingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">list_installations</a>(...) -> ListLibraryInstallationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the sites that installed the library this site shares, with the installed version and whether each site is outdated. The list includes only sites that the token and the user can access.

Returns 404 when the site never shared a library.

Requires permission to add library components or manage libraries on the site.

Required scope | `libraries:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.list_installations(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">share</a>(...) -> LibraryTaskAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Share this site's library with the workspace and publish a new version with the site's current components, variables, and assets. Use it for the first share and for each new version.

To preview the changes first, use [Start Library Share Changelog](/data/reference/libraries/start-share-changelog). To share an unshared library again without a new version, use [Update Library Settings](/data/reference/libraries/update-settings). Code libraries are shared from the [Webflow CLI](/cli/reference/webflow-cli), not this endpoint.

The share runs in the background. Poll [Get Library Share Status](/data/reference/libraries/get-share-status) until `status` is `finished` or `failed`.

Requires permission to share and manage libraries on the site.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.share(
    site_id="580e63e98c9a982ac9b8b741",
    description="Adds a pricing card component.",
    excluded_asset_folder_ids=[
        "NO_FOLDER"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Release notes for this version.
    
</dd>
</dl>

<dl>
<dd>

**excluded_asset_folder_ids:** `typing.Optional[typing.List[str]]` — Asset folders of this site to leave out of the library. `NO_FOLDER` leaves out assets outside any folder. Replaces the stored list. When omitted, the stored list stays.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get_share_status</a>(...) -> LibraryTaskStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the status of the site's latest library share: `pending`, `finished`, or `failed` with an error message.

Returns 404 when the site has no share. Statuses expire after 24 hours.

Requires permission to manage libraries on the site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get_share_status(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">start_share_changelog</a>(...) -> LibraryTaskAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start collecting what sharing this site's library would publish, compared with its latest shared version.

Collection runs in the background. Poll [Get Library Share Changelog Status](/data/reference/libraries/get-share-changelog-status) until `status` is `finished` or `failed`. A collection that is still running is reused.

Requires permission to manage libraries on the site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.start_share_changelog(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get_share_changelog_status</a>(...) -> LibraryShareChangelogStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get what sharing this site's library would publish, once the collection finishes. The result lists the changes since the latest shared version and the items a share would leave out because they aren't valid.

Returns 404 when the site has no changelog. Changelogs expire after 24 hours.

Requires permission to manage libraries on the site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get_share_changelog_status(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">push</a>(...) -> LibraryPushAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the sites that installed this site's library to its latest version. By default, the push updates every outdated site. Each update replaces the library's components on that site.

The `siteIds` in the response are the sites the push updates. The push runs in the background. Poll [Get Library Push Status](/data/reference/libraries/get-push-status) until `status` is `finished`.

Requires permission to manage libraries in the workspace, or to manage libraries on this site.

Required scope | `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.push(
    site_id="580e63e98c9a982ac9b8b741",
    site_ids=[
        "6a1f0c2e8b3d4a5f6e7d8c11"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `PushLibraryUpdatesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.libraries.<a href="src/webflow/sites/libraries/client.py">get_push_status</a>(...) -> LibraryPushStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get whether pushed updates of this site's library are still running. The status is `pending` while any site that installed the library has a library task running, and `finished` when none has. `pendingSiteIds` lists the sites still updating.

This status has no `failed` value. To check the result on each site, use [List Library Installations](/data/reference/libraries/list-installations).

Returns 404 when the site doesn't share a library.

Requires permission to manage libraries in the workspace, or to manage libraries on this site.

Required scope | `libraries:read` or `libraries:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.libraries.get_push_status(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Scripts
<details><summary><code>client.sites.scripts.<a href="src/webflow/sites/scripts/client.py">get_custom_code</a>(...) -> ScriptApplyList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get all scripts applied to a site by the App.

<Note title="Script Registration">
  To apply a script to a site or page, the script must first be registered to a site via the [Register Script](/data/reference/custom-code/custom-code/register-hosted) endpoints. Once registered, the script can be applied to a Site or Page using the appropriate endpoints. See the documentation on [working with Custom Code](/data/docs/custom-code) for more information.
</Note>

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.scripts.get_custom_code(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.scripts.<a href="src/webflow/sites/scripts/client.py">upsert_custom_code</a>(...) -> ScriptApplyList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Apply registered scripts to a site. If you have multiple scripts your App needs to apply or maintain on a site, ensure they are always included in the request body for this endpoint. To remove individual scripts, simply call this endpoint without the script in the request body.

<Note title="Script Registration">
  To apply a script to a site or page, the script must first be registered to a site via the [Register Script](/data/reference/custom-code/custom-code/register-hosted) endpoints. Once registered, the script can be applied to a Site or Page using the appropriate endpoints. See the documentation on [working with Custom Code](/data/docs/custom-code) for more information.
</Note>

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, ScriptApply
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.scripts.upsert_custom_code(
    site_id="580e63e98c9a982ac9b8b741",
    scripts=[
        ScriptApply(
            id="cms_slider",
            location="header",
            version="1.0.0",
            attributes={
                "my-attribute": "some-value"
            },
        ),
        ScriptApply(
            id="alert",
            location="header",
            version="0.0.1",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request:** `ScriptApplyList` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.scripts.<a href="src/webflow/sites/scripts/client.py">delete_custom_code</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove all scripts from a site applied by the App. This endpoint will not remove scripts from the site's registered scripts.

To remove individual scripts applied by the App, use the [Add/Update Custom Code](/data/reference/custom-code/custom-code-sites/upsert-custom-code) endpoint.

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.scripts.delete_custom_code(
    site_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.scripts.<a href="src/webflow/sites/scripts/client.py">list_custom_code_blocks</a>(...) -> ListCustomCodeBlocks</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a list of scripts that have been applied to a site and/or individual pages.

<Note title="Script Registration">
  To apply a script to a site or page, the script must first be registered to a site via the [Register Script](/data/reference/custom-code/custom-code/register-hosted) endpoints. Once registered, the script can be applied to a Site or Page using the appropriate endpoints.

  See the documentation on [working with Custom Code](/data/docs/custom-code) for more information.
</Note>

<Note>Access to this endpoint requires a bearer token obtained from an [OAuth Code Grant Flow](/data/reference/oauth-app).</Note>

Required scope | `custom_code:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.scripts.list_custom_code_blocks(
    site_id="580e63e98c9a982ac9b8b741",
    offset=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Forms
<details><summary><code>client.sites.forms.<a href="src/webflow/sites/forms/client.py">list_submissions_by_site</a>(...) -> FormSubmissionList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all form submissions for a given site with the ability to filter submissions by a centralized `elementId`.

Add `elementId` when you want to filter form submissions to a specific form in a site. You can get the `elementId` from the [List forms endpoint](/data/reference/forms/forms/list) (displayed as `formElementId` in the response).

<Note title="Forms in components">
When a form is used in a Webflow component definition, each instance of the component will yield a unique form. Adding the `elementId` in this request ensures this API response includes all submissions from that core form, wherever that form is used in instantiated components.
</Note>

Without `elementId`, the response also includes submissions that have no form or whose form was deleted. These submissions don't include the `schema`, `formElementId`, or `componentElementId` fields. Requests that use `elementId` don't return them.

`pagination.total` includes these submissions. Webflow caches the total for up to 24 hours.

Use the [List Form Submissions endpoint](/data/reference/forms/form-submissions/list-submissions) to list form submissions for a given form ID.

Required scope | `forms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.forms.list_submissions_by_site(
    site_id="580e63e98c9a982ac9b8b741",
    element_id="18259716-3e5a-646a-5f41-5dc4b9405aa0",
    offset=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**element_id:** `typing.Optional[str]` — Identifier for an element
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.forms.<a href="src/webflow/sites/forms/client.py">list_submissions</a>(...) -> FormSubmissionList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List form submissions for a given form ID within a specific site.

Use the [List Form Submissions by Site endpoint](/data/reference/forms/form-submissions/list-submissions-by-site) to list form submissions for a given site with the ability to filter by a `formElementId`.

Required scope | `forms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.forms.list_submissions(
    site_id="580e63e98c9a982ac9b8b741",
    form_id="580e63e98c9a982ac9b8b741",
    offset=1,
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**form_id:** `str` — Unique identifier for a Form
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.forms.<a href="src/webflow/sites/forms/client.py">get_submission</a>(...) -> FormSubmission</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get information about a form submission within a specific site.

If the form was deleted, the endpoint still returns the submission.

Required scope | `forms:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.forms.get_submission(
    site_id="580e63e98c9a982ac9b8b741",
    form_submission_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**form_submission_id:** `str` — Unique identifier for a Form Submission
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.forms.<a href="src/webflow/sites/forms/client.py">delete_submission</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a form submission within a specific site.

Required scope | `forms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.forms.delete_submission(
    site_id="580e63e98c9a982ac9b8b741",
    form_submission_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**form_submission_id:** `str` — Unique identifier for a Form Submission
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.forms.<a href="src/webflow/sites/forms/client.py">update_submission</a>(...) -> FormSubmission</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update hidden fields on a form submission within a specific site.

Required scope | `forms:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.forms.update_submission(
    site_id="580e63e98c9a982ac9b8b741",
    form_submission_id="580e63e98c9a982ac9b8b741",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**form_submission_id:** `str` — Unique identifier for a Form Submission
    
</dd>
</dl>

<dl>
<dd>

**form_submission_data:** `typing.Optional[typing.Dict[str, typing.Any]]` — An existing **hidden field** defined on the form schema, and the corresponding value to set
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Aeo Reports
<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">bot_traffic</a>(...) -> AeoBotTrafficResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the total number of requests made to the site by the AI bots Webflow tracks, over a time range. This counts bot requests, not visitors or page views. For visitor traffic, use the [Analyze API](/data/docs/working-with-analyze). Filter by bot provider or bot category.

Counts successful requests (HTTP `200` or `304`). Bot providers combine with OR, and `botCategory` narrows them further.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.bot_traffic(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    bot_providers=[
        "openai"
    ],
    bot_category="agent",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days. Can't be later than the start of the current UTC day, because today's data isn't available yet.
    
</dd>
</dl>

<dl>
<dd>

**bot_providers:** `typing.Optional[typing.Union[AeoBotProvider, typing.Sequence[AeoBotProvider]]]` — Count only bots from these providers. Repeat the parameter for more than one, such as `botProviders=openai&botProviders=anthropic`. Comma-separated values aren't accepted.
    
</dd>
</dl>

<dl>
<dd>

**bot_category:** `typing.Optional[AeoBotCategory]` — Count only bots in this category.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">bot_traffic_pages</a>(...) -> AeoBotTrafficPagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the pages and files that the AI bots Webflow tracks requested most over a time range, with each one's request count.

Results are sorted by `requestCount`, highest first, and aren't paginated. Each row is one combination of page, CMS item, and request path, so a page can appear more than once.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.bot_traffic_pages(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    bot_providers=[
        "openai"
    ],
    bot_category="agent",
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days. Can't be later than the start of the current UTC day, because today's data isn't available yet.
    
</dd>
</dl>

<dl>
<dd>

**bot_providers:** `typing.Optional[typing.Union[AeoBotProvider, typing.Sequence[AeoBotProvider]]]` — Count only bots from these providers. Repeat the parameter for more than one, such as `botProviders=openai&botProviders=anthropic`. Comma-separated values aren't accepted.
    
</dd>
</dl>

<dl>
<dd>

**bot_category:** `typing.Optional[AeoBotCategory]` — Count only bots in this category.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rows to return. Defaults to `100`, which is also the maximum.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">visibility</a>(...) -> AeoVisibilityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the share of answer engine responses that mention your organization, for a time range or as a daily or weekly series.

Without `timeseries`, returns one score for the whole time range. With `timeseries`, returns one score per day or week. Separate filters combine with AND, and values within one filter combine with OR. Requires an organization name in the site's Organization info.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.visibility(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    topic_ids=[
        "68cdb4b5a699862fcd8c1a02"
    ],
    prompt_ids=[
        "68cdb4b5a699862fcd8c1a01"
    ],
    answer_engine="chat-gpt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days.
    
</dd>
</dl>

<dl>
<dd>

**topic_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these topics. Get topic IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**prompt_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these prompts. Get prompt IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**answer_engine:** `typing.Optional[AeoAnswerEngineKey]` — Include only responses from this answer engine.
    
</dd>
</dl>

<dl>
<dd>

**timeseries:** `typing.Optional[AeoTimeseries]` — Return one score per day or week. Send both fields in bracket notation, such as `timeseries[granularityPeriod]=day&timeseries[bucketTimeZone]=America/New_York`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">visibility_breakdown</a>(...) -> AeoVisibilityBreakdownResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the visibility score for each topic or prompt over a time range, highest first.

Choose `breakdown=topic` or `breakdown=prompt`. A topic or prompt appears only if it has responses in the time range. Separate filters combine with AND, and values within one filter combine with OR. Requires an organization name in the site's Organization info.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.visibility_breakdown(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    breakdown="topic",
    limit=1,
    topic_ids=[
        "68cdb4b5a699862fcd8c1a02"
    ],
    prompt_ids=[
        "68cdb4b5a699862fcd8c1a01"
    ],
    answer_engine="chat-gpt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days.
    
</dd>
</dl>

<dl>
<dd>

**breakdown:** `ReportsVisibilityBreakdownRequestBreakdown` — Return one row per `topic` or per `prompt`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rows to return, up to `100`. Omit it to return every row.
    
</dd>
</dl>

<dl>
<dd>

**topic_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these topics. Get topic IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**prompt_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these prompts. Get prompt IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**answer_engine:** `typing.Optional[AeoAnswerEngineKey]` — Include only responses from this answer engine.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">citation_rate</a>(...) -> AeoCitationRateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns, for each topic or prompt, the share of responses with citations that cited one of your domains.

Your domains are your Allowed domains and your `webflow.io` subdomain, each with and without `www.`. The response lists them in `domains`. Results are sorted by `citationRate`, highest first, and aren't paginated. Separate filters combine with AND, and values within one filter combine with OR.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.citation_rate(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    breakdown="topic",
    topic_ids=[
        "68cdb4b5a699862fcd8c1a02"
    ],
    prompt_ids=[
        "68cdb4b5a699862fcd8c1a01"
    ],
    answer_engines=[
        "chat-gpt"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days.
    
</dd>
</dl>

<dl>
<dd>

**breakdown:** `ReportsCitationRateRequestBreakdown` — Return one row per `topic` or per `prompt`.
    
</dd>
</dl>

<dl>
<dd>

**topic_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these topics. Get topic IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**prompt_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these prompts. Get prompt IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**answer_engines:** `typing.Optional[typing.Union[AeoAnswerEngineKey, typing.Sequence[AeoAnswerEngineKey]]]` — Include only responses from these answer engines. Repeat the parameter for more than one, such as `answerEngines=chat-gpt&answerEngines=claude`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">top_cited_domains</a>(...) -> AeoTopCitedDomainsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the domains answer engines cited most, with each domain's share of all citations. For your domains, each row also lists its cited paths in `paths`. For other domains, `distinctPathCount` gives the approximate number of distinct cited paths.

Results are sorted by citation count, highest first. If one of your domains isn't in the top `limit`, it's added after the ranked rows, so the response can have more than `limit` rows.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.top_cited_domains(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    topic_ids=[
        "68cdb4b5a699862fcd8c1a02"
    ],
    answer_engines=[
        "chat-gpt"
    ],
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days.
    
</dd>
</dl>

<dl>
<dd>

**topic_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these topics. Get topic IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**answer_engines:** `typing.Optional[typing.Union[AeoAnswerEngineKey, typing.Sequence[AeoAnswerEngineKey]]]` — Include only responses from these answer engines. Repeat the parameter for more than one, such as `answerEngines=chat-gpt&answerEngines=claude`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of top domains to return. Defaults to `5`, up to a maximum of `100`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">cited_domain_paths</a>(...) -> AeoCitedDomainPathsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the cited paths on one domain, with each path's share of all citations.

`domain` can be any domain, not only yours. Results are sorted by `citationRate`, highest first, and aren't paginated.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.cited_domain_paths(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    domain="example.org",
    topic_ids=[
        "68cdb4b5a699862fcd8c1a02"
    ],
    answer_engines=[
        "chat-gpt"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days.
    
</dd>
</dl>

<dl>
<dd>

**domain:** `str` — The domain, as a bare hostname such as `example.com`, with no scheme, path, or port. Matched exactly, so `www.example.com` is a different domain. Send internationalized domains in punycode.
    
</dd>
</dl>

<dl>
<dd>

**topic_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these topics. Get topic IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**answer_engines:** `typing.Optional[typing.Union[AeoAnswerEngineKey, typing.Sequence[AeoAnswerEngineKey]]]` — Include only responses from these answer engines. Repeat the parameter for more than one, such as `answerEngines=chat-gpt&answerEngines=claude`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">page_citation_share</a>(...) -> AeoPageCitationShareResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one page's share of all citations to your domains, optionally broken down by prompt.

For a CMS item, send `collectionId` and `itemSlug` along with `pageId`. With `breakdown=prompt`, returns each prompt's share of this page's citations, sorted by `citationShare`, highest first.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.page_citation_share(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    page_id="68cdb4b5a699862fcd8c1a30",
    collection_id="68cdb4b5a699862fcd8c1a40",
    item_slug="dont-panic",
    breakdown="prompt",
    answer_engines=[
        "chat-gpt"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days.
    
</dd>
</dl>

<dl>
<dd>

**page_id:** `str` — The page ID. For a CMS item, the ID of its template page.
    
</dd>
</dl>

<dl>
<dd>

**collection_id:** `typing.Optional[str]` — The CMS collection ID, for a CMS item. Send it with `itemSlug`.
    
</dd>
</dl>

<dl>
<dd>

**item_slug:** `typing.Optional[str]` — The CMS item's slug, for a CMS item. Send it with `collectionId`.
    
</dd>
</dl>

<dl>
<dd>

**breakdown:** `typing.Optional[typing.Literal]` — Set to `prompt` to return one row per prompt that cited the page.
    
</dd>
</dl>

<dl>
<dd>

**answer_engines:** `typing.Optional[typing.Union[AeoAnswerEngineKey, typing.Sequence[AeoAnswerEngineKey]]]` — Include only responses from these answer engines. Repeat the parameter for more than one, such as `answerEngines=chat-gpt&answerEngines=claude`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">competitor_citations</a>(...) -> AeoCompetitorCitationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the newest responses that cited a competitor's domain and none of your domains.

Competitor domains come from the competitors in the site's Organization info. Results are sorted by `timestamp`, newest first, and aren't paginated.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.competitor_citations(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    topic_ids=[
        "68cdb4b5a699862fcd8c1a02"
    ],
    answer_engines=[
        "chat-gpt"
    ],
    limit=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days.
    
</dd>
</dl>

<dl>
<dd>

**topic_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these topics. Get topic IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**answer_engines:** `typing.Optional[typing.Union[AeoAnswerEngineKey, typing.Sequence[AeoAnswerEngineKey]]]` — Include only responses from these answer engines. Repeat the parameter for more than one, such as `answerEngines=chat-gpt&answerEngines=claude`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of responses to return. Defaults to `10`, up to a maximum of `1000`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.reports.<a href="src/webflow/sites/aeo/reports/client.py">citations</a>(...) -> AeoCitationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists answer engine responses over a time range, newest first, with every citation and mention in each.

Includes responses that cited nothing. To get the next page, set `offset` to the previous `offset` plus `limit`. Rows can shift between pages if new responses arrive in the time range.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.reports.citations(
    site_id="580e63e98c9a982ac9b8b741",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-09-08T00:00:00+00:00"),
    topic_ids=[
        "68cdb4b5a699862fcd8c1a02"
    ],
    prompt_ids=[
        "68cdb4b5a699862fcd8c1a01"
    ],
    answer_engines=[
        "chat-gpt"
    ],
    limit=1,
    offset=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `datetime.datetime` — Inclusive start of the time range. Must be a UTC timestamp ending in `Z`, such as `2026-09-01T00:00:00Z`. Offsets and date-only values aren't accepted. Seconds and milliseconds are optional.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `datetime.datetime` — Exclusive end of the time range. Must be a UTC timestamp ending in `Z`, and later than `startTime`. The range can be at most 100 days.
    
</dd>
</dl>

<dl>
<dd>

**topic_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these topics. Get topic IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**prompt_ids:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Include only these prompts. Get prompt IDs from [List Prompts](/data/reference/aeo-analytics/list-prompts). Repeat the parameter for more than one, up to 50.
    
</dd>
</dl>

<dl>
<dd>

**answer_engines:** `typing.Optional[typing.Union[AeoAnswerEngineKey, typing.Sequence[AeoAnswerEngineKey]]]` — Include only responses from these answer engines. Repeat the parameter for more than one, such as `answerEngines=chat-gpt&answerEngines=claude`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of responses to return. Defaults to `100`, up to a maximum of `1000`.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of responses to skip. Defaults to `0`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Aeo Prompts
<details><summary><code>client.sites.aeo.prompts.<a href="src/webflow/sites/aeo/prompts/client.py">list</a>(...) -> AeoPromptListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the site's tracked prompts, with each prompt's topic and status. By default, returns `active`, `paused`, and `pending` prompts. To include archived prompts, set `status` to `archived` or `all`.

Results are sorted by `createdAt`, newest first. To get the next page, pass `nextCursor` as `cursor`.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.prompts.list(
    site_id="580e63e98c9a982ac9b8b741",
    topic_id="68cdb4b5a699862fcd8c1a02",
    status="active",
    limit=1,
    cursor="cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**topic_id:** `typing.Optional[str]` — Include only prompts in this topic. A topic that isn't on this site returns no prompts.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[PromptsListRequestStatus]` — Include only prompts with this status. `all` includes every status. Omit it to include `active`, `paused`, and `pending` prompts.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of prompts to return. Defaults to `50`, up to a maximum of `100`.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The `nextCursor` from the previous page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sites Aeo PromptExecutions
<details><summary><code>client.sites.aeo.prompt_executions.<a href="src/webflow/sites/aeo/prompt_executions/client.py">list</a>(...) -> AeoPromptExecutionListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists answer engine responses to the site's prompts, newest first, with the mentions and citations in each. Covers the last 90 days unless you set a time range.

Executions older than 90 days aren't listed, so a time range that doesn't overlap the last 90 days returns no results. Results are sorted by `createdAt`, newest first. To get the next page, pass `nextCursor` as `cursor`.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.prompt_executions.list(
    site_id="580e63e98c9a982ac9b8b741",
    prompt_id="68cdb4b5a699862fcd8c1a01",
    topic_id="68cdb4b5a699862fcd8c1a02",
    answer_engine="chat-gpt",
    start_time=datetime.datetime.fromisoformat("2026-09-01T00:00:00+00:00"),
    end_time=datetime.datetime.fromisoformat("2026-10-01T00:00:00+00:00"),
    include_raw_response=True,
    limit=1,
    cursor="cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**prompt_id:** `typing.Optional[str]` — Include only executions of this prompt. Can't be sent with `topicId`.
    
</dd>
</dl>

<dl>
<dd>

**topic_id:** `typing.Optional[str]` — Include only executions of prompts in this topic. Can't be sent with `promptId`.
    
</dd>
</dl>

<dl>
<dd>

**answer_engine:** `typing.Optional[AeoAnswerEngineKey]` — Include only responses from this answer engine.
    
</dd>
</dl>

<dl>
<dd>

**start_time:** `typing.Optional[datetime.datetime]` — Include only executions created at or after this time. Must be a UTC timestamp ending in `Z`. Defaults to 90 days before `endTime`.
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `typing.Optional[datetime.datetime]` — Include only executions created before this time. Must be a UTC timestamp ending in `Z`. Defaults to now. The range can be at most 90 days.
    
</dd>
</dl>

<dl>
<dd>

**include_raw_response:** `typing.Optional[bool]` — Set to `true` to include each execution's full response text in `rawResponse`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of executions to return. Defaults to `25`, which is also the maximum.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The `nextCursor` from the previous page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sites.aeo.prompt_executions.<a href="src/webflow/sites/aeo/prompt_executions/client.py">get</a>(...) -> AeoPromptExecution</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one prompt execution, including the full response text while it's still stored.

Executions older than 90 days are returned without `rawResponse`. Executions are deleted 120 days after they're created. This endpoint takes no query parameters.

<Warning title="AEO analytics entitlement required">This endpoint requires a site or workspace with the AEO analytics entitlement, and Webflow AI must be enabled for the workspace.</Warning>

<Note title="Concurrency limit: 1 request at a time">Each access token can have one AEO request in flight at a time, across all AEO Analytics endpoints. Additional concurrent requests return `429 Too Many Requests`. Wait for your in-flight request to finish, or for the `Retry-After` interval, then retry.</Note>

Required scope | `sites:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.sites.aeo.prompt_executions.get(
    site_id="580e63e98c9a982ac9b8b741",
    execution_id="68cdb4b5a699862fcd8c1a10",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**site_id:** `str` — Unique identifier for a Site
    
</dd>
</dl>

<dl>
<dd>

**execution_id:** `str` — The prompt execution ID, from [List Prompt Executions](/data/reference/aeo-analytics/list-prompt-executions).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Workspaces AuditLogs
<details><summary><code>client.workspaces.audit_logs.<a href="src/webflow/workspaces/audit_logs/client.py">get_workspace_audit_logs</a>(...) -> WorkspaceAuditLogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get audit logs for a workspace.

<Warning title="Enterprise & workspace API token only">This endpoint requires an Enterprise workspace and a workspace token with the `workspace_activity:read` scope. Create a workspace token from your workspace dashboard integrations page to use this endpoint.</Warning>

Required scope | `workspace_activity:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment
import datetime

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.workspaces.audit_logs.get_workspace_audit_logs(
    workspace_id_or_slug="hitchhikers-workspace",
    limit=1,
    offset=1,
    sort_order="asc",
    event_type="user_access",
    from_=datetime.datetime.fromisoformat("2025-06-22T16:00:31+00:00"),
    to=datetime.datetime.fromisoformat("2025-07-22T16:00:31+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_id_or_slug:** `str` — Unique identifier or slug for a Workspace
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to be returned (max limit: 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset used for pagination if the results have more than limit records
    
</dd>
</dl>

<dl>
<dd>

**sort_order:** `typing.Optional[AuditLogsGetWorkspaceAuditLogsRequestSortOrder]` — Sorts the results by asc or desc
    
</dd>
</dl>

<dl>
<dd>

**event_type:** `typing.Optional[AuditLogsGetWorkspaceAuditLogsRequestEventType]` — The event type to filter by
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[datetime.datetime]` — The start date to filter by
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[datetime.datetime]` — The end date to filter by
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Workspaces Members
<details><summary><code>client.workspaces.members.<a href="src/webflow/workspaces/members/client.py">list_members</a>(...) -> WorkspaceMembersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the members and invites of a workspace. `invites` includes pending, declined, and expired invites.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `workspace_members:read`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.workspaces.members.list_members(
    workspace_id="580e63e98c9a982ac9b8b741",
    limit=1,
    email="email",
    roles=[
        "owner"
    ],
    cursor="cursor",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_id:** `str` — Unique identifier for a Workspace. Find it with [List Workspaces](/data/reference/enterprise/workspace-management/list) (workspace API tokens and Data Client apps), or with `authorization.authorizedTo.workspaceIds` from [Get Authorization Info](/data/reference/token/introspect). With a site token, read `workspaceId` from [Get Site](/data/reference/sites/get).
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to return. Defaults to `50`, up to a maximum of `100`.
    
</dd>
</dl>

<dl>
<dd>

**email:** `typing.Optional[str]` — Filter to the Member or invite with this email address
    
</dd>
</dl>

<dl>
<dd>

**roles:** `typing.Optional[typing.Union[MembersListMembersRequestRolesItem, typing.Sequence[MembersListMembersRequestRolesItem]]]` — Comma-separated Workspace Roles to filter Members and invites by
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — Cursor returned in `pagination.nextCursor` of the previous response
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workspaces.members.<a href="src/webflow/workspaces/members/client.py">invite_member</a>(...) -> InviteWorkspaceMemberResponseBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Invite a user to a workspace.

Set `workspaceRole` to `client` to invite a collaborator client to one Site. Client invites require exactly one `siteAccess` entry. Repeat the request with another Site to extend a compatible pending client invite.

Client invites create collaborator relationships only. This endpoint does not accept `sitePlan` or `canPublish`.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `workspace_members:write`

`workspaceRole` and `defaultSiteRole` together decide what the invitee can do and what role the dashboard shows for them once they accept. Submit only one of the combinations below — the dashboard's own role picker never produces any other pairing.

| `workspaceRole` | `defaultSiteRole` | Shown in the dashboard as |
|---|---|---|
| `admin` | `site_manager` | Admin |
| `member` | `site_manager` | Site manager |
| `member` | `designer` | Designer |
| `member` | `marketer` | Marketer |
| `member` | `content_editor` | Content editor |
| `member` | `custom` | The custom Site Role's own name. Requires `defaultSiteRoleId`. |
| `reviewer` | `reviewer` | Reviewer |

Admins always have access to every site in the workspace, so an Admin invite can't include a list of specific sites. For Member and Reviewer invites, you can either give the same role on all sites, or list specific sites. In both cases, use the pairings in the table above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow, WithDefaultSiteRole
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.workspaces.members.invite_member(
    workspace_id="580e63e98c9a982ac9b8b741",
    request=WithDefaultSiteRole(
        email="sam.okafor@example.com",
        workspace_role="member",
        default_site_role="designer",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_id:** `str` — Unique identifier for a Workspace. Find it with [List Workspaces](/data/reference/enterprise/workspace-management/list) (workspace API tokens and Data Client apps), or with `authorization.authorizedTo.workspaceIds` from [Get Authorization Info](/data/reference/token/introspect). With a site token, read `workspaceId` from [Get Site](/data/reference/sites/get).
    
</dd>
</dl>

<dl>
<dd>

**request:** `InviteWorkspaceMemberRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workspaces.members.<a href="src/webflow/workspaces/members/client.py">remove_member</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a member from a workspace. This removes active members only. To cancel a pending invite, use [Bulk Remove Workspace Members](/data/reference/enterprise/workspace-members/bulk-remove-members).

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `workspace_members:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.workspaces.members.remove_member(
    workspace_id="580e63e98c9a982ac9b8b741",
    member_id="62fa5e47f6b8256f4641c5bd",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_id:** `str` — Unique identifier for a Workspace. Find it with [List Workspaces](/data/reference/enterprise/workspace-management/list) (workspace API tokens and Data Client apps), or with `authorization.authorizedTo.workspaceIds` from [Get Authorization Info](/data/reference/token/introspect). With a site token, read `workspaceId` from [Get Site](/data/reference/sites/get).
    
</dd>
</dl>

<dl>
<dd>

**member_id:** `str` — Unique identifier for a Member
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workspaces.members.<a href="src/webflow/workspaces/members/client.py">update_member_role</a>(...) -> WorkspaceMember</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a workspace member's role.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `workspace_members:write`

`role` and `defaultSiteRole` together decide what the member can do and what role the dashboard shows for them. Submit only one of the combinations below — the dashboard's own role picker never produces any other pairing.

| `role` | `defaultSiteRole` | Shown in the dashboard as |
|---|---|---|
| `admin` | `site_manager` | Admin |
| `member` | `site_manager` | Site manager |
| `member` | `designer` | Designer |
| `member` | `marketer` | Marketer |
| `member` | `content_editor` | Content editor |
| `member` | `custom` | The custom Site Role's own name. Requires `defaultSiteRoleId`. |
| `reviewer` | `reviewer` | Reviewer |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.workspaces.members.update_member_role(
    workspace_id="580e63e98c9a982ac9b8b741",
    member_id="62fa5e47f6b8256f4641c5bd",
    role="admin",
    default_site_role="site_manager",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_id:** `str` — Unique identifier for a Workspace. Find it with [List Workspaces](/data/reference/enterprise/workspace-management/list) (workspace API tokens and Data Client apps), or with `authorization.authorizedTo.workspaceIds` from [Get Authorization Info](/data/reference/token/introspect). With a site token, read `workspaceId` from [Get Site](/data/reference/sites/get).
    
</dd>
</dl>

<dl>
<dd>

**member_id:** `str` — Unique identifier for a Member
    
</dd>
</dl>

<dl>
<dd>

**role:** `UpdateWorkspaceMemberRoleRequestBodyRole` — The Workspace Role to assign
    
</dd>
</dl>

<dl>
<dd>

**default_site_role:** `UpdateWorkspaceMemberRoleRequestBodyDefaultSiteRole` — The Member's default Site Role. Required on every request — unlike the dashboard's own role editor, this endpoint never derives it from the Member's current role.
    
</dd>
</dl>

<dl>
<dd>

**default_site_role_id:** `typing.Optional[str]` — ID of the custom Site Role named by `defaultSiteRole`. Requires `defaultSiteRole` to be `custom`, and rejected with any other `defaultSiteRole`. Rejected if the id doesn't name a custom Site Role belonging to this workspace.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workspaces.members.<a href="src/webflow/workspaces/members/client.py">bulk_update_member_roles</a>(...) -> WorkspaceBulkRoleChangeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the role of multiple workspace members and invites in one request. An invite can be updated regardless of status — pending, declined, or expired.

This answers `200` once the batch is applied, even when every item failed — a per-item problem is reported in `results` rather than failing the whole request. IDs are deduplicated before processing, so `results` can be shorter than the request; match a result back to your input by `id`, not by position.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `workspace_members:write`

`role` and `defaultSiteRole` together decide what every id in the batch can do and what role the dashboard shows for them. Submit only one of the combinations below — the dashboard's own role picker never produces any other pairing.

| `role` | `defaultSiteRole` | Shown in the dashboard as |
|---|---|---|
| `admin` | `site_manager` | Admin |
| `member` | `site_manager` | Site manager |
| `member` | `designer` | Designer |
| `member` | `marketer` | Marketer |
| `member` | `content_editor` | Content editor |
| `member` | `custom` | The custom Site Role's own name. Requires `defaultSiteRoleId`. |
| `reviewer` | `reviewer` | Reviewer |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.workspaces.members.bulk_update_member_roles(
    workspace_id="580e63e98c9a982ac9b8b741",
    member_ids=[
        "62fa5e47f6b8256f4641c5bd",
        "62fa5e47f6b8256f4641c5be"
    ],
    invite_ids=[
        "63fa5e47f6b8256f4641c5bf"
    ],
    role="member",
    default_site_role="designer",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_id:** `str` — Unique identifier for a Workspace. Find it with [List Workspaces](/data/reference/enterprise/workspace-management/list) (workspace API tokens and Data Client apps), or with `authorization.authorizedTo.workspaceIds` from [Get Authorization Info](/data/reference/token/introspect). With a site token, read `workspaceId` from [Get Site](/data/reference/sites/get).
    
</dd>
</dl>

<dl>
<dd>

**role:** `BulkUpdateWorkspaceMemberRolesRequestBodyRole` — The Workspace Role to assign to every id in the batch
    
</dd>
</dl>

<dl>
<dd>

**default_site_role:** `BulkUpdateWorkspaceMemberRolesRequestBodyDefaultSiteRole` — The default Site Role to assign to every id in the batch
    
</dd>
</dl>

<dl>
<dd>

**member_ids:** `typing.Optional[typing.List[str]]` — IDs of active Members to update
    
</dd>
</dl>

<dl>
<dd>

**invite_ids:** `typing.Optional[typing.List[str]]` — IDs of invites to update, regardless of status
    
</dd>
</dl>

<dl>
<dd>

**default_site_role_id:** `typing.Optional[str]` — ID of the custom Site Role named by `defaultSiteRole`. Requires `defaultSiteRole` to be `custom`, and rejected with any other `defaultSiteRole`. Rejected if the id doesn't name a custom Site Role belonging to this workspace.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.workspaces.members.<a href="src/webflow/workspaces/members/client.py">bulk_remove_members</a>(...) -> WorkspaceBulkRemoveResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove multiple members from a workspace and cancel multiple pending invites, in one request. This is the only endpoint that cancels an invite. [Remove Workspace Member](/data/reference/enterprise/workspace-members/remove-member) removes active members only.

Removing a member revokes their access to the whole workspace and frees their seat. Cancelling an invite stops it from being accepted. Both are broader than [Revoke Site Access](/data/reference/enterprise/site-access/remove-member), which removes a person from one site and leaves their workspace membership in place.

This endpoint shares its path with [Bulk Update Workspace Member Roles](/data/reference/enterprise/workspace-members/bulk-update-member-roles). `POST` changes roles. `DELETE` removes members and cancels invites.

### Partial success

This endpoint answers `200` once it has processed the batch, even when some or all of the items failed. Individual ids can fail while others succeed, so read `summary` and `results` instead of relying on the status code. Match each result back to your input by `id`, not by position. Ids are deduplicated before processing, so `results` can be shorter than the request.

A `4xx` response means the whole request was refused before anything was removed. It carries no per-item report.

A failed item is left unchanged, with one exception. If an item fails with `internal_error`, the member or invite may already have been removed. Check the list of workspace members before you retry it.

<Warning title="Enterprise Only">This endpoint requires an Enterprise workspace.</Warning>

Required scope | `workspace_members:write`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from webflow import Webflow
from webflow.environment import WebflowEnvironment

client = Webflow(
    access_token="<token>",
    environment=WebflowEnvironment.DATA_API,
)

client.workspaces.members.bulk_remove_members(
    workspace_id="580e63e98c9a982ac9b8b741",
    member_ids=[
        "62fa5e47f6b8256f4641c5bd",
        "62fa5e47f6b8256f4641c5be",
        "62fa5e47f6b8256f4641c5c0"
    ],
    invite_ids=[
        "63fa5e47f6b8256f4641c5bf"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_id:** `str` — Unique identifier for a Workspace. Find it with [List Workspaces](/data/reference/enterprise/workspace-management/list) (workspace API tokens and Data Client apps), or with `authorization.authorizedTo.workspaceIds` from [Get Authorization Info](/data/reference/token/introspect). With a site token, read `workspaceId` from [Get Site](/data/reference/sites/get).
    
</dd>
</dl>

<dl>
<dd>

**member_ids:** `typing.Optional[typing.List[str]]` — IDs of active Members to remove
    
</dd>
</dl>

<dl>
<dd>

**invite_ids:** `typing.Optional[typing.List[str]]` — IDs of pending invites to cancel
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>


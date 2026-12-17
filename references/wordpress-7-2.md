# WordPress 7.2 changes for plugin code

Use this file when a plugin targets or must keep working on WordPress 7.2 (released 2026-12-08). Sites still run older versions: gate 7.2-only APIs with `function_exists()` or a version check, and keep the older code path while you support older cores. Read the installed core source before relying on any signature below.

Overview: <https://developer.wordpress.org/news/2026/12/whats-new-for-developers-december-2026/>. Field Guide: <https://make.wordpress.org/core/2026/11/20/wordpress-7-2-field-guide/>.

## Editor screens: Entity Fields and Entity Actions (7.2+)

Before building a custom inspector panel, Quick Edit field, or DataViews bulk action for a post type, check these core APIs. Each pairs a PHP declaration of the serializable parts with a JS script module that supplies the callbacks and components.

- Entity Fields (`wp-includes/entity-fields.php`): `wp_register_entity_fields( $origin, $kind, $name, $fields, $script_module = null )`, `wp_update_entity_fields()`, `wp_unregister_entity_fields( $kind, $name, $ids = null )`, `wp_get_registered_entity_fields( $kind, $name )`, `wp_register_entity_field_collection( $directory )`. Register only on the `wp_entity_fields_api_init` action. Exposed at `/wp/v2/entity-fields`.
- Entity Actions (`wp-includes/entity-actions.php`): `wp_register_entity_actions( $origin, $kind, $name, $actions, $script_module = null )`, `wp_unregister_entity_actions()`, `wp_get_registered_entity_actions()`. Register only on the `wp_entity_actions_api_init` action.
- `$origin` is your plugin slug; `$kind`/`$name` are e.g. `postType`/`page`. Read the file docblocks for the definition shapes, and the dev note for JS examples: <https://make.wordpress.org/core/2026/11/24/extending-the-inspector-and-site-editor-screens-in-wordpress-7-2/>.

The post and site editor inspectors are now built with DataForm (dev note: <https://make.wordpress.org/core/2026/11/24/the-editor-inspector-is-now-built-with-dataform/>). Per the dev note, `PluginDocumentSettingPanel`, `PluginPostStatusInfo`, `removeEditorPanel` and Preferences toggles keep working; `wp.editPost.__experimentalPluginPostExcerpt` no longer renders (move it to `PluginDocumentSettingPanel`); the `InspectorControls` `__experimentalGroup` prop is removed; CSS aimed at the old panel markup stops matching. Re-test any plugin sidebar on 7.2.

## Abilities API exposure (7.2+)

- `register_post_type()` and `register_setting()` accept `show_in_abilities` (default false), which lets the core abilities (`core/content-query`, `core/settings-get`) reach the post type or setting, subject to the user's capabilities. Never opt in a setting that holds a secret (API keys, tokens).
- `wp_register_ability()` accepts `required_capabilities`; on 7.2+ it can replace a capability-only `permission_callback`. Keep `permission_callback` if the plugin supports older cores.
- Detail: the `wp-abilities-api` skill.

## Media uploads

7.2 extends client-side image processing to the Media Library grid, Add New Media File and the `wp.media` modal, in Chromium 137+ (`wp-includes/media.php`); other browsers keep the classic path. On the client-side path the upload goes through the REST API (`POST /wp/v2/media`, then `/sideload` per sub-size, then `/finalize`), so code that detects uploads from the request breaks:

- `$_POST['action']` is not `upload-attachment`, and `DOING_AJAX` is not defined.
- The parent post arrives as the REST `post` parameter, not `post_id`.
- The original goes through `wp_handle_upload()`; sub-sizes go through `wp_handle_sideload()`. Hook both `wp_handle_upload_prefilter` and `wp_handle_sideload_prefilter`, or attachment hooks, instead of sniffing the request.
- Per the dev note, multisite upload quota counts every sub-size.
- Return false from `wp_client_side_media_processing_enabled` to force server-side processing.

Dev note: <https://make.wordpress.org/core/2026/11/17/media-changes-in-wordpress-7-2/>.

## Application passwords (7.2+)

The `wp_create_application_password` and `wp_update_application_password` actions now pass unslashed data (`wp-includes/class-wp-application-passwords.php`). Remove `wp_unslash()` from those callbacks on 7.2+, or values containing backslashes get corrupted.

## Deprecated in 7.2

| Deprecated | Use instead |
| --- | --- |
| `_truncate_post_slug()` | `wp_truncate_slug( $slug, $length = 200 )`, which core still marks `@access private`; guard with `function_exists()` |
| `script_concat_settings()`, `_print_scripts()`, `_print_styles()` | Nothing: script and style concatenation is removed. `wp-admin/load-scripts.php` returns 410. Enqueue normally. |
| `compression_test()`, `wp_ajax_wp_compression_test()` | Nothing. Per the dev note, `COMPRESS_SCRIPTS`, `COMPRESS_CSS` and `ENFORCE_GZIP` do nothing. |
| `wp_start_cross_origin_isolation_output_buffer()` | `wp_send_document_isolation_policy_header()` |
| `wp_add_crossorigin_attributes()` | Nothing |
| `wp_kses_html_error()` | Nothing |

## Admin UI

- Appearance > Add Theme is back as `$submenu['themes.php'][6]`, so the Editor, Customize, Fonts and Menus keys shift by one (Header and Background keep theirs). Find submenu items by slug, never by numeric key.
- "Howdy" moved from the `my-account` toolbar node title into the `user-info` node (`wp-includes/admin-bar.php`). Code that edits the `my-account` title to replace "Howdy" no longer finds it.

## JavaScript

- jQuery Migrate 3.6.0 ships in 7.2 (`wp-includes/script-loader.php`); jQuery 4 is planned for 7.3. Clear Migrate warnings in the console now: <https://make.wordpress.org/core/2026/11/17/preparing-for-jquery-4-with-wordpress-7-2/>.
- If the plugin bundles WordPress packages instead of using the script handles (`wp-components`), rebuild against the fixed versions listed in <https://make.wordpress.org/core/2026/11/16/update-bundled-wordpress-packages-and-wordpress-build-to-fix-css-module-class-name-collisions/>.

## Updates

A `.git` file (worktree or submodule) now counts as a VCS checkout (`automatic_updates_is_vcs_checkout`), so plugins checked out that way stop auto-updating.

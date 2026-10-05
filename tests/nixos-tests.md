# Run Tests

```console
std //src/tests/tests:run
```

# Spin up Test VM (long running & preserving state)

```console
std //tests/nixos-tests/nixos-tests:run-vm+
>>> start_all()
```

You can also change iptable to reach the machine under 80/443, respectively

```console
sudo iptables -t nat -I OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-ports 4433
sudo iptables -t nat -I OUTPUT -p tcp -d 127.0.0.1 --dport 443 -j REDIRECT --to-ports 8080
```

The test VM's site runs under the frx.localhost domain, i.e. erp.frx.localhost
(see `networking.domain` in `src/nixos/testrig.nix`). Inside the VM `*.localhost`
resolves to loopback via systemd-resolved; on the host make sure it does too
(systemd-resolved does by default), otherwise add to `/etc/hosts`:

```
127.0.0.1 frx.localhost
127.0.0.1 erp.frx.localhost
```

The testrig TLS certificate (`src/nixos/test-{ca,cert,key}.pem`) is a minica
certificate valid for ~2 years; regenerate it when it expires:

```console
minica --domains '*.frx.localhost,frx.localhost'
```

# Known Failing Tests

Last full run: frappe v15.121.3 — `Tests: 1743, Failing: 17, Errors: 48`
(identical failure set as v15.120.1 except one order-dependent datetime test).
The runner exits 0 regardless, so the nixos test passes; compare against this list
when bumping frappe.

## Expected: read-only `/nix/store` or `sites/assets`

Tests that write into the app source tree or the (store-provided) assets folder:

- `frappe.gettext.test_translate.TestTranslate.*` (writes `.pot`/`.po`/`locale`)
- `frappe.tests.test_translate.TestTranslate.test_python_extractor`, `test_translation_with_context`
- `frappe.core.doctype.translation.test_translation.test_multi_language_translations`
- `frappe.tests.test_search.TestSearch.test_*_in_foreign_language`
- `frappe.custom.doctype.customize_form.TestCustomizeForm.*` (setUpClass creates a doctype folder)
- `frappe.tests.test_dashboard_connections.TestDashboardConnections.*` (same)
- `frappe.tests.test_website.TestWebsite.test_static_page`
- `frappe.tests.test_commands.TestBenchBuild.test_build_assets_size_check`

## Expected: not a git repo / no network

- `frappe.tests.test_utils.TestAppParser.test_app_name_parser`, `TestChangeLog.test_get_remote_url`
- `frappe.email.test_smtp.TestSMTP.*`, `frappe.tests.test_email.TestEmailIntegrationTest.*` (`smtp.example.com`)
- `frappe.integrations.doctype.connected_app.TestConnectedApp.test_web_application_flow`
- `frappe.core.doctype.file.test_file.TestFile.test_make_thumbnail`

## Expected: database is managed by NixOS (no DB admin from within the site)

`frappe.tests.test_commands.TestCommands.test_restore` recreates the database with a
fresh random user which frappix' mariadb setup does not grant. **It leaves the site
pointing at a broken database for the remainder of the run**, which cascades into:

- `frappe.tests.test_commands.{TestBackups,TestCommands,TestDBUtils,TestRemoveApp}.*`
- every later `Table 'tabToDo' doesn't exist` / `Access denied for user '_…'` error
- `frappe.tests.test_db.TestDB.test_bulk_insert`, `test_bulk_update`
- `frappe.core.doctype.activity_log.TestActivityLog.test_brute_security`
- `frappe.tests.test_password_strength.TestPasswordStrength.test_long_password`

## Flaky / order dependent

- `frappe.core.doctype.rq_job.test_rq_job.TestRQJob.*` (timing / memory thresholds in the VM)
- `frappe.tests.test_perf.TestPerformance.test_req_per_seconds_basic`
- `frappe.tests.test_fmt_datetime.TestFmtDatetime.test_format_datetime` /
  `frappe.tests.test_utils.TestDateUtils.test_get_datetime` (one of the two fails, depending
  on the state left behind by `test_restore`)

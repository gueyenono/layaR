# Working on layaR

layaR is an R package for running Laya System 1 decision models locally. It returns
calibrated probabilities for choice, score, and yes/no (`noul`) questions. The R
API calls the upstream `laya-onnx` crate through extendr, and the crate runs inference
with ONNX Runtime (ORT). Prediction requires a local ONNX checkpoint and runtime.

## Where to work

- `R/questions.R`, `R/presets.R`, `R/predict.R`, `R/annotate.R`, and `R/results.R`
  cover question construction, prediction, and result conversion. `R/text.R`
  provides language detection and email helpers that run without a checkpoint.
- `R/engine.R` manages Rust pointers and cached engines. `R/models.R` finds,
  downloads, and imports models. `R/runtime.R` resolves and installs ORT.
- `src/rust/src/` is the native bridge. `questions.rs` and `results.rs` translate
  the Python SDK formats. Inference lives upstream in `NandhaKishorM/laya` under
  `laya-rust/`. See `plan/layaR.md` for design history and `plan/upstream-issues.md`
  for upstream work. Check the implementation and manifests for current behavior.

## Contracts to preserve

- Use `to_json()` and `from_json()` in `R/json.R` at the bridge. Preserve field
  order, object and array shapes, and the integer versus double distinction.
  `to_json()` uses `digits = I(17)` and `always_decimal = TRUE` because the model
  reads serialized state and a change in numeric formatting can change its input.
- Follow `src/rust/src/envelope.rs` for fallible native calls and `rs_unwrap()`
  for R callers. Use `laya_abort(kind = ...)` for R-side errors. Document new
  kinds in `R/conditions.R` and assert `laya_error_<kind>` in tests. Document new
  public options in `R/layaR-package.R`.
- Keep the lazy default engine cache, reconnection after deserialization, and
  fork protection in `R/engine.R`. Reuse engines and close test engines when done
  because each loaded checkpoint takes substantial memory.
- Keep `load-dynamic` enabled and default features disabled on `laya-onnx` and
  `ort`. ORT loads at runtime, and R handles model downloads. Runtime lookup uses
  `options(layaR.onnxruntime = ...)`, then `ORT_DYLIB_PATH`, then layaR's install
  under `tools::R_user_dir("layaR", "data")`. Share one ORT environment per R
  process. A failed load can be retried, and changing a successfully loaded library
  requires restarting R.
- For upstream upgrades, keep `src/rust/Cargo.toml`, `src/rust/Cargo.lock`, and the
  version constants (`LAYA_ONNX_REV`, `LAYA_ONNX_VERSION`, and `ORT_VERSION`) in
  `src/rust/src/lib.rs` in sync. Check the ORT compatibility minimum in `DESCRIPTION`
  and the download version, minimum, checksum, and size in `R/runtime.R`. Run full
  model parity when changing the inference dependency.

## Build and test

- Build with `R CMD INSTALL .`. `DESCRIPTION` and `src/rust/Cargo.toml` declare the
  toolchain minimums (currently R 4.2 and Rust 1.92). Windows uses Rtools and the
  `x86_64-pc-windows-gnu` Rust target. The build regenerates `R/extendr-wrappers.R`
  through `src/rust/document.rs`. Make wrapper changes at the Rust source.
- Run `Rscript -e 'devtools::test()'` or target a file with
  `Rscript -e 'devtools::test(filter = "questions")'`. Run
  `Rscript -e 'devtools::check()'` for package-level changes.
- Model-backed tests require local checkpoints and ORT. The default model root is
  `file.path(tools::R_user_dir("layaR", "cache"), "onnx")`. Most tests use the
  normal model lookup, while `test-bridge.R` uses the `multilingual` checkpoint
  directly under that default root. Missing models skip the model-backed tests.
  `LAYAR_TEST_RUNTIME=true` lets test helpers download missing ORT and report load
  failures as test failures.
- Run the core parity cases with
  `NOT_CRAN=true Rscript -e 'devtools::test(filter = "parity")'`. Add
  `LAYAR_PARITY=all` for every case across the installed checkpoints. For changes
  to inference or the bridge, check which checkpoints actually ran. The parity
  and text fixtures come from upstream's Python-recorded golden tests. Regenerate
  them with `Rscript data-raw/make_fixtures.R [golden-dir]`, which defaults to
  `laya-repo/laya-rust/tests/golden`.
- CI's `R-CMD-check.yaml` exercises the package with ORT and without checkpoints.
  `model-tests.yaml` exercises model inference on Linux, macOS, and Windows.
  `install-check.yaml` smoke-tests the published r-universe binary on macOS and
  Windows.

## Documentation and contributions

- Edit roxygen comments in `R/` and run `Rscript -e 'devtools::document()'` to
  regenerate `man/` and `NAMESPACE`. Add new help topics for exported functions to
  the reference index in `_pkgdown.yml`. Record user-visible changes under the
  development heading in `NEWS.md`.
- Edit `README.Rmd` and regenerate `README.md` with `devtools::build_readme()`.
  Edit the `.Rmd.orig` vignette and article sources. For changes to evaluated
  examples, install the current package and run `Rscript data-raw/knit_vignettes.R
  [name ...]` with the required models available. For prose-only changes, update
  the source and precomputed `.Rmd` together.
- Declare runtime R dependencies in `DESCRIPTION` under `Imports`. Keep `rlang`
  there because `cli`'s condition helpers need it. After Rust dependency changes,
  regenerate `LICENSE.note` with `rextendr::write_license_note()` and retain its
  ONNX Runtime and fixture attribution notes.
- Commit or push only when asked. Use a feature branch and PR for changes destined
  for `main`.

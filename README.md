# Vampire Corridor Planning Tasks

This repository contains a PDDL domain that models the vampire/slayer scenario from the course exercise plus a set of benchmark instances (`exercise-b/vampire/p01.pddl` … `p10.pddl`). The goal is to toggle lights via a switchboard until the slayer defeats the vampire under the stated movement and combat rules.

## Domain Highlights
- `toggle-light` flips the light status of a room while triggering movement rules for the vampire and the slayer. Movements are encoded with conditional effects so they depend on the lighting of neighbouring rooms before the switch is flipped.
- `watch-fight` resolves combat whenever both characters end up in the same room. Conditional effects capture who wins: the slayer triumphs in lit rooms or in rooms containing garlic; otherwise the vampire wins if combat happens in darkness without garlic.
- The domain only uses two actions as required by the template. Fighting is indicated by the `fighting` predicate, which prevents further switches until the fight is observed.

## Fast Downward
1. **Build** (from `downward/`):
   ```bash
   ./build.py release
   ```
   On macOS with Apple Clang, you may need a C++20-compliant standard library (e.g. via Homebrew `llvm@16` or `gcc@13`) because the upstream code now relies on `std::ranges`. If the build fails with errors such as `no member named 'any_of' in namespace 'std::ranges'`, rebuild using a newer compiler, for example:
   ```bash
   CXX=/opt/homebrew/opt/llvm/bin/clang++ ./build.py release
   ```

2. **Run** (example for `p01`):
   ```bash
   ./fast-downward.py --alias seq-sat-lama-2011 \
       exercise-b/vampire/domain.pddl \
       exercise-b/vampire/p01.pddl \
       --plan-file plans/p01.plan
   ```
   Successful runs should produce plans with costs: `6, 4, 7, 5, 4, 12, 11, 10, 13, 8` for `p01` … `p10` respectively. Plans are written to `sas_plan` by default, or to the path supplied via `--plan-file`.

3. **Validate** (optional, requires VAL):
   ```bash
   validate exercise-b/vampire/domain.pddl \
       exercise-b/vampire/p01.pddl \
       sas_plan
   ```

## Troubleshooting
- **Build fails with `std::ranges` errors** – Install a newer compiler/standard library (LLVM 16+ or GCC 11+) and rebuild via the `CXX=... ./build.py release` command above.
- **`--alias` with `--plan-file` error** – Put `--plan-file` before `--alias` or omit it so the alias controls the full pipeline.

## Repository Layout
- `exercise-b/vampire/domain.pddl` – Domain definition with completed conditional effects.
- `exercise-b/vampire/p*.pddl` – Problem instances referenced in the assignment.
- `downward/` – Checked-out Fast Downward planner sources and build tool.

## Acknowledgements
Domain and instances are derived from the IF688 course exercise; Fast Downward is maintained by the AI Planning group at the University of Basel.

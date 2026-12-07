# MIT-only migration

Target: all new TesseraGrid GizmoOS application releases under MIT exclusively, with GizmoOS remaining GPLv3. Historical GPL grants remain intact.

Release gates:
- Confirm copyright holder authorization for original application code and tests, including code imported from GizmoOS native applications.
- Audit SDK macros and linker script; use MIT-authorized interface files or independently implemented ABI equivalents. No GPL-only code in distributed application binaries.
- Keep packaging tools and OS host-model tests external; audit test source provenance.
- Update LICENSE, source notices, README and release metadata only after rights clearance.
- Rebuild text and graphics binaries, compare behavior and run host and physical hardware tests.

Current upstream SDK include defines syscall constants and a BRK macro; app.ld defines the application memory layout. These are the specific build interfaces to isolate. The existing build does not explicitly link kernel objects.

Do not publish an MIT release until these gates are satisfied.

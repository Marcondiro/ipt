# ipt

Rust bindings to `ipt.sys`, the in-box Windows kernel driver that drives Intel® Processor Trace (PT)
hardware.

There is no public Microsoft header or documentation for this driver's `DeviceIoControl` interface; this
crate provides its own typed request/response layouts for it.

`Ipt` is the entry point: open the device, then call one method per driver operation
(`start_process_trace`, `get_trace_buffer`, `configure_thread_address_filter_range`, ...).

`ipt.sys` is an internal OS component, not a supported public API, therefore its shape can change between Windows
builds without notice. Treat this crate as best effort; only Microsoft & friends know how stable it
really is.

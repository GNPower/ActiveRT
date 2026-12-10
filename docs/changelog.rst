Changelog
=========

v1.2.1 (2026-12-10)
--------------------

- Fixed: ``ACTIVERT_EVENT_POOL_DEFINE`` pool storage was a plain ``uint8_t`` array with only 1-byte alignment, which could misalign events at ``-Os``. It is now 8-byte aligned
- ``ACTIVERT_ALIGNED(n)`` portable alignment macro (GCC/Clang, MSVC, C11 ``_Alignas``), overridable in ``activert_user_config.h``
- The ``activert_event_pool_create`` example now aligns caller-provided pool memory and documents the requirement
- Documentation: the Helper Macros page shows the real ``ACTIVERT_EVENT_POOL_DEFINE`` expansion and an aligned ``activert_event_pool_init_static`` example, and ``ACTIVERT_ALIGNED`` is listed under Platform Overrides
- Documentation: removed the stale per-pool FreeRTOS mutex (replaced by critical sections in 1.1.0) from the user guide, README and diagrams, dropped ``configUSE_MUTEXES`` from the installation requirements, and corrected the pool RAM footprint

v1.2.0 (2026-08-30)
--------------------

- ``activert_active_set_enabled`` / ``activert_active_is_enabled`` enable/disable an Active Object without destroying it. Posts are rejected with ``-1`` and events already queued are discarded rather than dispatched
- ``activert_active_post_wait`` / ``activert_active_post_to_queue_wait`` post an event and block the calling task until the dispatch handler returns
- ``ACTIVERT_POST_WAIT_OK`` / ``FAILED`` / ``TIMEOUT`` / ``DROPPED`` return codes, each defining who owns the event afterwards
- ``ACTIVERT_ENABLE_POST_WAIT`` configuration macro (default 1) gating the synchronous post API and the completion pointer it adds to ``activert_event_t``
- ``activert_enable`` / ``activert_disable`` convenience aliases
- New user guide pages: Enabling and Disabling Active Objects, Synchronous Posting
- Fixed: the MISRA-C check fetched FreeRTOS V11.1.0 while ``activert_config.h`` requires 11.2.0 and the resulting ``#error`` was suppressed. The test script now fetches V11.2.0
- Fixed: the MISRA tests rewrites ``ACTIVERT_CLI_GET_TOKEN`` to a call whose declaration was never included, reporting Mandatory Rule 17.3 on every CLI command. The analysis file is now included
- Documentation: ``workflows.md`` described a deleted ``docs.yml`` workflow and a gh-pages deploy. It now covers Read the Docs and the real release sequence. The README no longer points the API 
  reference at GitHub Pages, and its docs build instructions cover the virtual environment
- Fixed: ``docs/Doxyfile.in`` did not predefine ``ACTIVERT_ENABLE_POST_WAIT``, so the entire synchronous post API was absent from the generated API reference
- Fixed: the ``cppcheck`` CI job passed no FreeRTOS include path. It now fetches the V11.2.0 kernel headers, and ``preprocessorErrorDirective`` is no longer suppressed

v1.1.0 (2026-06-26)
--------------------

- Windows test support via the FreeRTOS Windows simulator (``MSVC_MINGW`` port), a ``windows-test`` CMake preset, and a ``windows-latest`` CI job
- ``ACTIVERT_QUEUE_SET_STORAGE_BYTES`` and ``ACTIVERT_NOTIFY_QUEUE_SET_STORAGE_BYTES`` sizing macros, the notification variant including the semaphore slot
- ``ACTIVERT_COMPILER_BARRIER`` portable compiler barrier (GCC/Clang/MSVC)
- Regression, dynamic-allocation-path, and multi-Active-Object stress tests
- Event pool thread-safety moved from a mutex to interrupt-masking critical sections, so task and ISR pool operations mutually exclude
- Fixes: pool corruption across task and ISR context, NULL queue dereference in notification-only Active Objects, undersized notification queue-set storage, 
  unallocated queue array in dynamic creation, dangling statistics-registry entries after destroy, double free of a pool event, duplicate registry entries on 
  re-init, leaked ``ACTIVERT_POOL_OVERFLOW_DYNAMIC`` events, health-check thresholds in bytes, and runtime bounds checks on ``activert_active_post_to_queue``

v1.0.0 (2026-02-28)
--------------------

- Loop task variant (``activert_active_create_loop_static``, ``ACTIVERT_ACTIVE_DEFINE_LOOP`` / ``ACTIVERT_ACTIVE_INIT_LOOP``)
- Platform abstraction macros: ``ACTIVERT_MALLOC``, ``ACTIVERT_FREE``, ``ACTIVERT_ENTER_CRITICAL``, ``ACTIVERT_EXIT_CRITICAL``
- ``ACTIVERT_ENABLE_CLI`` configuration guard (CLI guarded separately from stats)
- FreeRTOS 10.x and 11.x compatibility (``StaticQueueSet_t`` detected via version check)
- ``activert_active_stop()`` — clean AO shutdown via ``TERM_SIG``
- ``activert_active_get_stack_high_water()`` — stack monitoring
- Statistics reset API: ``activert_stats_reset_active``, ``activert_stats_reset_pool``, ``activert_stats_reset_all``
- Telemetry export: ``activert_stats_export`` / ``activert_stats_get_export_size``
- Real-time monitoring callbacks: ``activert_stats_monitor_queue_depth``, ``activert_stats_monitor_pool_exhaustion``, ``activert_stats_monitor_stack_usage``
- ``is_static`` flag and ``activert_static_mem_t`` tracking in Active Object struct
- Version macros (``ACTIVERT_VERSION``, ``ACTIVERT_VERSION_CHECK``) and convenience aliases in ``activert.h``

v0.7.0 (2026-01-24)
--------------------

- Task notification support: semaphore-based and ``xTaskNotify``-based hybrid modes
- ``activert_active_create_with_notification_static`` — AO with queue + notification
- ``activert_active_notify`` and ``activert_active_notify_from_isr``
- ``activert_notify_handler_t`` callback type and ``activert_notification_t`` struct

v0.6.0 (2026-01-10)
--------------------

- CLI command layer: ``summary``, ``list``, ``show``, ``pool``, ``health``, ``reset``, ``perf``, ``report``, ``help``
- Health check API with ``ACTIVERT_HEALTH_OK`` / ``WARNING`` / ``CRITICAL`` levels
- Warning thresholds: queue utilisation >80%, pool exhaustion, drop rate >5%, low stack
- Critical thresholds: queue overflow, pool failure rate >50%, stack overflow risk
- Performance profiling summary: ``activert_stats_get_perf_summary``, ``find_slowest_active``, ``find_busiest_active``
- Formatting helpers: ``activert_cli_format_bytes``, ``activert_cli_format_percent``

v0.5.0 (2025-12-27)
--------------------

- Global statistics registry: ``activert_stats_register_active``, ``activert_stats_register_pool``
- Per-AO statistics: events processed, events dropped, notifications received
- Per-queue statistics: posts attempted/succeeded/failed, current depth, peak depth
- Per-pool statistics: allocs attempted/succeeded/failed, current allocated, peak allocated
- System-wide totals and report generation functions
- Queue statistics helpers: ``activert_queue_get_utilization``, ``activert_queue_print_stats``

v0.4.0 (2025-12-13)
--------------------

- Multi-queue Active Objects with ``QueueSetHandle_t`` routing
- ``activert_queue_config_t`` — per-queue signal base, signal count, depth, and pool
- Queue management utilities: ``activert_queue_get_depth``, ``activert_queue_get_free_space``, ``activert_queue_is_full``, ``activert_queue_is_empty``, ``activert_queue_flush``, ``activert_queue_get_config``

v0.3.0 (2025-11-29)
--------------------

- ISR-safe event posting: ``activert_active_post_from_isr``
- ISR-safe event pool: ``activert_event_pool_alloc_from_isr``, ``activert_event_pool_free_from_isr``

v0.2.0 (2025-11-15)
--------------------

- Packed bit-per-slot bitmap for event pool allocation
- Overflow policy enforcement: ``ACTIVERT_POOL_OVERFLOW_DROP``, ``ACTIVERT_POOL_OVERFLOW_ASSERT``, ``ACTIVERT_POOL_OVERFLOW_DYNAMIC``
- ``activert_event_pool_init_static()`` — fully static (zero-heap) pool initialisation

v0.1.0 (2025-11-01)
--------------------

- Initial Active Object implementation over FreeRTOS tasks and single-queue dispatch
- ``activert_event_t`` base event structure with signal and owning-pool pointer
- Event pool with mutex protection and basic bitmap allocation
- Dispatch handler pattern with ``INIT_SIG`` and ``TERM_SIG`` lifecycle signals
- ``activert_active_post`` — post event to Active Object from task context

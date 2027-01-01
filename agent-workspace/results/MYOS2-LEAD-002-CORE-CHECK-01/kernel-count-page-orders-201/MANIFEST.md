---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-COUNT-PAGE-ORDERS-201"
batch: 201
record_type: "author_package_manifest"
evidence_class: "固定对象、原字节与普通值模型"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-61"
author_task_id: "01a277b6-465d-7ee1-a10c-2bd05650a6b4"
produced_by: "gpt-6.2-sol"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
publication_assignment: "MYOS2-A-X16"
coordinator_task_id: "01a2774a-a608-7312-9911-47c115a34886"
coordinator_model_per_owner: "gpt-6.3-astra / ultra"
publication_state: "AWAITING_X16_PUBLICATION"
date: "2026-12-15"
date_timezone: "Asia/Shanghai"
phase: 2
base_snapshot: "time（分支名）"
source_pin_short12: "a039d9803ade"
contract_short12: "d2e3f4811b40"
inputs_read: ["agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-byte-case-mapping200-reviewed-count-page-orders201.md","mykernel/include/linux/kernel/bitops.h","mykernel/include/linux/kernel/asm-generic/getorder.h","mykernel/include/linux/kernel/ctype.h","mykernel/include/linux/lib/string_helpers.h","mykernel/scripts/options_flags.cmake","mykernel/debug/panic.c","agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md","agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","agent-workspace/conventions.md","agent-workspace/tasks/00-gpt-task-protocol-v2.md","agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml"]
status: "final"
open_questions: ["R200-01 至 R200-04 等待具名独审。","MyOS2:201:U201-01 和 50 项历史待证见延期原账。"]
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
read_channel: "mixed"
read_channel_detail: "本人读取 Git 固定原字节及 GitHub 只读 GET，按身份收据取私有阅读位置。"
startup_selfcheck_quote: "2. **唯一可写区**：`agent-workspace/results/<你的任务号>/`。只许**新增**文件；不改内核源码、不改 tasks/ 任务书、不碰其他任务号的目录、不改本公约。"
write_retry_log: "NOT_APPLICABLE_AUTHOR_NO_REMOTE_WRITE_REQUEST"
branch_canary_quotes: ["\t-m64 -mcmodel=kernel -fverbose-asm \\","\tthis_cpu = smp_processor_id();"]
branch_canary_direct_sources: {"compiler_flags":{"time":{"value":"\t-m64 -mcmodel=kernel -fverbose-asm \\","location":{"source":"OPTT","lines":[32,32],"sha256_short12":"eaff0a1510e6"},"matches":{"time":1,"historical_source_master":0,"direct_master":1}},"historical_source_master":{"value":"\t-m64 -mcmodel=large -fverbose-asm \\","location":{"source":"OPTH","lines":[32,32],"sha256_short12":"7d1829eaf4fa"},"matches":{"time":0,"historical_source_master":1,"direct_master":0}},"direct_master":{"value":"\t-m64 -mcmodel=kernel -fverbose-asm \\","location":{"source":"OPTM","lines":[32,32],"sha256_short12":"eaff0a1510e6"},"matches":{"time":1,"historical_source_master":0,"direct_master":1}}},"panic_cpu":{"time":{"value":"\tthis_cpu = smp_processor_id();","location":{"source":"PANT","lines":[79,79],"sha256_short12":"fbc05cdd7f27"},"matches":{"time":1,"historical_source_master":0,"direct_master":1}},"historical_source_master":{"value":"\tthis_cpu = raw_smp_processor_id();","location":{"source":"PANH","lines":[79,79],"sha256_short12":"274d8814828a"},"matches":{"time":0,"historical_source_master":1,"direct_master":0}},"direct_master":{"value":"\tthis_cpu = smp_processor_id();","location":{"source":"PANM","lines":[79,79],"sha256_short12":"fbc05cdd7f27"},"matches":{"time":1,"historical_source_master":0,"direct_master":1}}}}
first_G00: {"logical_record":"author-g00/verified.json","sha256_short12":"00a99436de32","at":"2026-12-15T11:24:11+08:00","result":"PASS","author_bound":"MYOS2-LEAD-002-CODEX-EXEC-61","markers":{"present_unique":407,"absent":540,"201_release":1,"201_historical_five_batch_hold":1,"201_current_formal_author":0,"201_author_probe_identity":"MYOS2-LEAD-002-CODEX-EXEC-61"},"fixed_files":{"C271":{"path":"agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md","commit_short12":"d2e3f4811b40","blob_short12":"aae41fc5e242","sha256_short12":"c8c3239d5f69","bytes":74176,"LF":421,"raw_paths_equal":["git_fixed","active_contents","fixed_contents","api_blob"]},"R200":{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md","commit_short12":"d2e3f4811b40","blob_short12":"9371b610718c","sha256_short12":"6690f2d0078e","bytes":30060,"LF":241,"raw_paths_equal":["git_fixed","active_contents","fixed_contents","api_blob"]},"CP200":{"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-byte-case-mapping200-reviewed-count-page-orders201.md","commit_short12":"d2e3f4811b40","blob_short12":"8a9f2626400b","sha256_short12":"c6187e4aceb2","bytes":10021,"LF":173,"raw_paths_equal":["git_fixed","active_contents","fixed_contents","api_blob"]}},"reads_original_review":{"bytes":25740,"LF":150,"published_lines":[92,241],"sha256_short12":"44b52e167054","review_identity":{"source":"R200","lines":[98,107],"sha256_short12":"7a625ed15999"},"adoption_identity":{"source":"R200","lines":[53,62],"sha256_short12":"d41be5b43b43"},"retained_closure_basis":{"source":"R200","lines":[225,229],"sha256_short12":"7194b58ddbe9"},"open_basis":{"source":"R200","lines":[231,239],"sha256_short12":"5f7233a6b233"}},"trees":{"lead":{"ref":"refs/heads/agent/MYOS2-LEAD-002","short12":"d2e3f4811b40","tree_short12":"cea0b3d74925","nontree":1992,"parents_short12":["42ee771ca3c9"]},"exec":{"ref":"refs/heads/claude/dazzling-cori-q0dnyt","short12":"1e3cea1b4afd","tree_short12":"53532bc23805","nontree":2530,"parents_short12":["e0e958f2f59d"]},"time":{"ref":"refs/heads/time","short12":"a039d9803ade","tree_short12":"fa8d26ffa2cf","nontree":1107,"parents_short12":["d5e628d64af9"]},"master":{"ref":"refs/heads/master","short12":"265f8a5a04cd","tree_short12":"6573fbc8756d","nontree":1256,"parents_short12":["e8e60cd19540","a039d9803ade"]}},"prs":{"16":{"head_short12":"d2e3f4811b40","base_metadata_short12":"de3bb1df906a","state":"OPEN","draft":false,"merged":false,"body_utf16_length":65532,"body_fingerprint":"3c8e3dd980873053","discussion_fingerprint":"9c4bfb3c250b764c","page_lengths":{"issue-comments":[38,0],"inline-comments":[0],"reviews":[1,0]},"counts":{"issue-comments":38,"inline-comments":0,"reviews":1}},"17":{"head_short12":"1e3cea1b4afd","base_metadata_short12":"de3bb1df906a","state":"OPEN","draft":true,"merged":false,"body_utf16_length":65507,"body_fingerprint":"e242a2cbaab799f2","discussion_fingerprint":"889b1ae7df08210a","page_lengths":{"issue-comments":[100,100,100,100,3,0],"inline-comments":[0],"reviews":[30,0]},"counts":{"issue-comments":403,"inline-comments":0,"reviews":30}}},"comment_ids":{"review_and_271_release":7705856268,"PR16_navigation":7705860147,"200_author_delivery":7704644387},"execution_parent":"1e3cea1b4afd","empty_target":true,"two_PRs_open":[16,17],"historical_source_master":"e8e60cd19540","prior_200_compare":{"parent":"e0e958f2f59d","unchanged":2524},"previous_window":{"completed":"5/5","release_201_status_at_that_time":"HOLD_UNTIL_OWNER_RESUMES","checkpoint":{"source":"CP200","lines":[98,104],"sha256_short12":"7110dc2b7f8f"}},"owner_resume":{"local_logical_record":"owner-resume.bound.json","native_turn":"01a277b3-3e3d-7212-8fe0-8889d75dea13","at":"2026-12-15T03:16:05.370Z","window":[201,202,203,204,205],"stop_before_author":206}}
actual_author_G04: "PENDING_X16_PUBLICATION"
mainline_acceptance: "PENDING"
personal_guidance: {"receipt":"read-ledger.json","sha256_short12":"ce080d616577","task_received":true,"refresh_completed":true,"fixed_rule_entries":28,"project_documents":16,"work_order_lines":[1,610],"adopted_MA":"MyOS2 1.1-r10.359，01–14 与 16 共 15 条全文和接收配套","Mne":"接收与命名指定局部","Mne_guidance":"no","actual_return_first":"2026-12-15T03:20:40.335Z","actual_return_last":"2026-12-15T03:21:57.129Z"}
self_check: {"verified_claims":4,"quotes_reconfirmed":4,"downgraded_to_inferred":0}
P6_basis: {"measured":{"verified_claims":4,"quotes_reconfirmed":4,"downgraded_to_inferred":0},"file_counts":{"MANIFEST.md":0,"kernel-count-page-orders.md":0,"facts-and-boundaries.yaml":0,"kernel-count-page-orders-paths.dot":0,"deferred-findings.yaml":0,"evidence.md":4},"windows":{"Q1":{"symbol":"get_bitmask_order","published_label":{"source":"E201","lines":[133,133],"sha256_short12":"bee0b4c1f785"},"published_window":{"source":"E201","lines":[135,136],"sha256_short12":"ba1ec8074eb4"},"fixed_window":{"source":"BO","lines":[44,45],"sha256_short12":"ba1ec8074eb4"},"declaration":{"source":"BO","lines":[40,41],"sha256_short12":"94c4417c7255"},"measured":{"bytes":93,"TAB":5,"LF":2,"sha256_short12":"ba1ec8074eb4"}},"Q2":{"symbol":"get_count_order","published_label":{"source":"E201","lines":[143,143],"sha256_short12":"c18f086d3316"},"published_window":{"source":"E201","lines":[145,148],"sha256_short12":"9f0f0ae81f7b"},"fixed_window":{"source":"BO","lines":[166,169],"sha256_short12":"9f0f0ae81f7b"},"declaration":{"source":"BO","lines":[164,165],"sha256_short12":"c1b9af7cc103"},"measured":{"bytes":56,"TAB":7,"LF":4,"sha256_short12":"9f0f0ae81f7b"}},"Q3":{"symbol":"get_count_order_long","published_label":{"source":"E201","lines":[155,155],"sha256_short12":"7fda061304a7"},"published_window":{"source":"E201","lines":[157,159],"sha256_short12":"e3cf313cb6a7"},"fixed_window":{"source":"BO","lines":[180,182],"sha256_short12":"e3cf313cb6a7"},"declaration":{"source":"BO","lines":[178,179],"sha256_short12":"bb24055df49d"},"measured":{"bytes":59,"TAB":7,"LF":3,"sha256_short12":"e3cf313cb6a7"}},"Q4":{"symbol":"get_order","published_label":{"source":"E201","lines":[166,166],"sha256_short12":"e1c1080acf79"},"published_window":{"source":"E201","lines":[168,171],"sha256_short12":"0509bf698041"},"fixed_window":{"source":"GO","lines":[40,43],"sha256_short12":"0509bf698041"},"declaration":{"source":"GO","lines":[29,30],"sha256_short12":"d106e0cd16ca"},"measured":{"bytes":59,"TAB":9,"LF":4,"sha256_short12":"0509bf698041"}}},"count_rule":{"source":"PRO","lines":[55,65],"sha256_short12":"f3b00d9d6555"}}
coverage: {"count_cases":14,"page_cases":14,"page_coordinates":28,"graph_records_per_graph":40,"doc_corrections_awaiting_review":4,"project_runtime":"NOT_RUN"}
R200_02: {"qualified_id":"CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02","status":"OPEN_AWAITING_INDEPENDENT_REVIEW","original_reported":{"source":"M200","lines":[48,48],"sha256_short12":"0e8543609eb8"},"original_rule":{"source":"M200","lines":[49,49],"sha256_short12":"c38e20a77889"},"protocol":{"source":"PRO","lines":[55,65],"sha256_short12":"f3b00d9d6555"},"original_sample_nav":{"source":"M200","lines":[215,223],"sha256_short12":"b58910340eab"},"original_manifest_versions":{"source":"M200","lines":[209,213],"sha256_short12":"d5c83c4c404f"},"returned_by":{"source":"R200","lines":[235,235],"sha256_short12":"705bfad82f4c"},"declared":{"verified_claims":4,"quotes_reconfirmed":4,"downgraded_to_inferred":0},"remeasured":{"verified_claims":4,"quotes_reconfirmed":4,"downgraded_to_inferred":0},"file_counts":{"M200":0,"S200":0,"F200":0,"G200":0,"D200":0,"E200":4},"windows":{"Q1":{"symbol":"__toupper","old_label":{"source":"E200","lines":[66,66],"sha256_short12":"70cc9f2da34f"},"old_quote":{"source":"E200","lines":[68,69],"sha256_short12":"6451e7fb9316"},"fixed_quote":{"source":"HC","lines":[57,58],"sha256_short12":"6451e7fb9316"},"fixed_declaration":{"source":"HC","lines":[55,56],"sha256_short12":"4aedb7d54620"},"old_explanation":{"source":"E200","lines":[64,64],"sha256_short12":"2ac9a47fcd7c"},"measurement":{"bytes":44,"TAB":4,"LF":2,"sha256_short12":"6451e7fb9316"}},"Q2":{"symbol":"__tolower","old_label":{"source":"E200","lines":[76,76],"sha256_short12":"aa47dde07da5"},"old_quote":{"source":"E200","lines":[78,79],"sha256_short12":"9faf26713b8a"},"fixed_quote":{"source":"HC","lines":[51,52],"sha256_short12":"9faf26713b8a"},"fixed_declaration":{"source":"HC","lines":[49,50],"sha256_short12":"66a46e2482bb"},"old_explanation":{"source":"E200","lines":[74,74],"sha256_short12":"fe4ec8214aee"},"measurement":{"bytes":44,"TAB":4,"LF":2,"sha256_short12":"9faf26713b8a"}},"Q3":{"symbol":"string_upper","old_label":{"source":"E200","lines":[86,86],"sha256_short12":"a47f42ba9acf"},"old_quote":{"source":"E200","lines":[88,90],"sha256_short12":"aab16304bda8"},"fixed_quote":{"source":"STR","lines":[95,97],"sha256_short12":"aab16304bda8"},"fixed_declaration":{"source":"STR","lines":[93,94],"sha256_short12":"71b38095a310"},"old_explanation":{"source":"E200","lines":[84,84],"sha256_short12":"1e4f4d168e12"},"measurement":{"bytes":54,"TAB":7,"LF":3,"sha256_short12":"aab16304bda8"}},"Q4":{"symbol":"string_lower","old_label":{"source":"E200","lines":[97,97],"sha256_short12":"79d23505ecde"},"old_quote":{"source":"E200","lines":[99,101],"sha256_short12":"4b62ee3fd4b6"},"fixed_quote":{"source":"STR","lines":[102,104],"sha256_short12":"4b62ee3fd4b6"},"fixed_declaration":{"source":"STR","lines":[100,101],"sha256_short12":"6f1b5fe138ac"},"old_explanation":{"source":"E200","lines":[95,95],"sha256_short12":"f55f39dea19b"},"measurement":{"bytes":54,"TAB":7,"LF":3,"sha256_short12":"4b62ee3fd4b6"}}},"previous_six_version_and_tag_counts":{"M200":{"source":"M200","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md","commit":"1e3cea1b4afd","blob":"f36d4239356d","sha256":"2c7bf8284b4c","bytes":114508,"LF":273,"equal_sources":["git_fixed","active_contents","fixed_contents","api_blob"],"label_count":0},"S200":{"source":"S200","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping.md","commit":"1e3cea1b4afd","blob":"4f12482a9800","sha256":"907a0e615548","bytes":34517,"LF":172,"equal_sources":["git_fixed","active_contents","fixed_contents","api_blob"],"label_count":0},"F200":{"source":"F200","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml","commit":"1e3cea1b4afd","blob":"dd25840500d2","sha256":"b8e75a2f1d6c","bytes":297396,"LF":1184,"equal_sources":["git_fixed","active_contents","fixed_contents","api_blob"],"label_count":0},"G200":{"source":"G200","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping-paths.dot","commit":"1e3cea1b4afd","blob":"ae0aa0c50e9f","sha256":"a3f841747555","bytes":52373,"LF":85,"equal_sources":["git_fixed","active_contents","fixed_contents","api_blob"],"label_count":0},"D200":{"source":"D200","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","commit":"1e3cea1b4afd","blob":"beebd5fe6c80","sha256":"6668aecdfb02","bytes":67022,"LF":166,"equal_sources":["git_fixed","active_contents","fixed_contents","api_blob"],"label_count":0},"E200":{"source":"E200","path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md","commit":"1e3cea1b4afd","blob":"9277d8eaa2a2","sha256":"adf51c36839b","bytes":62434,"LF":195,"equal_sources":["git_fixed","active_contents","fixed_contents","api_blob"],"label_count":4}}}
R200_03: {"qualified_id":"CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03","status":"OPEN_AWAITING_INDEPENDENT_REVIEW","prev_personal_guidance":{"source":"M200","lines":[50,50],"sha256_short12":"a2495db65462"},"prior_G00_separate":{"source":"M200","lines":[51,52],"sha256_short12":"07c209bb9151"},"prior_G00_at":"2026-12-14T23:21:46+08:00","historical_review":{"source":"R200","lines":[237,237],"sha256_short12":"63295df35f57"},"publication_scope":{"source":"C270","lines":[345,345],"sha256_short12":"978ec9eda018"},"recovered_receipt":{"logical_name":"read-ledger.json","sha256_short12":"d6d728783ccd","bytes":21743,"LF":581,"raw_field_ranges":{"identity_and_required":[2,7],"all_28_entries":[8,317],"work_order":[10,18],"MA_release":[186,194],"MA_full":[307,315],"group_rows":[318,391],"adoption_scope":[580,580]},"project_documents":16,"required_entries":28,"work_order_lines":[1,610],"adopted_MA":"1.1-r10.359","groups":[{"number_range":[0,0],"fields":[320,325],"time_line":325,"captured_local_mtime":"2026-12-14T23:20:56.788236+08:00"},{"number_range":[1,3],"fields":[328,333],"time_line":333,"captured_local_mtime":"2026-12-14T23:20:56.807853+08:00"},{"number_range":[4,7],"fields":[336,341],"time_line":341,"captured_local_mtime":"2026-12-14T23:20:56.825553+08:00"},{"number_range":[8,11],"fields":[344,349],"time_line":349,"captured_local_mtime":"2026-12-14T23:20:56.841525+08:00"},{"number_range":[12,15],"fields":[352,357],"time_line":357,"captured_local_mtime":"2026-12-14T23:20:56.860968+08:00"},{"number_range":[16,20],"fields":[360,365],"time_line":365,"captured_local_mtime":"2026-12-14T23:20:56.879088+08:00"},{"number_range":[21,24],"fields":[368,373],"time_line":373,"captured_local_mtime":"2026-12-14T23:20:56.895947+08:00"},{"number_range":[25,26],"fields":[376,381],"time_line":381,"captured_local_mtime":"2026-12-14T23:20:56.915147+08:00"},{"number_range":[27,27],"fields":[384,389],"time_line":389,"captured_local_mtime":"2026-12-14T23:20:56.932659+08:00"}]}}
frozen_candidate_versions: {"S201":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders.md","blob_short12":"982d0c7273ea","sha256_short12":"6c8e8109fda9","bytes":32895,"LF":260},"F201":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml","blob_short12":"570e3d7344a4","sha256_short12":"d00dcf8acbfa","bytes":210686,"LF":301},"G201":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders-paths.dot","blob_short12":"7c627da4c812","sha256_short12":"ea9aaf8bb44f","bytes":116257,"LF":120},"D201":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","blob_short12":"3275c3664b30","sha256_short12":"54578677248f","bytes":55956,"LF":174},"E201":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/evidence.md","blob_short12":"a01d85175d5a","sha256_short12":"546fb01c41e4","bytes":62183,"LF":279}}
graph_sample_locations: {"F201":{"version":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml","blob_short12":"570e3d7344a4","sha256_short12":"d00dcf8acbfa","bytes":210686,"LF":301},"sample":{"source":"E201","lines":[181,220],"sha256_short12":"224126518cb5"},"count":40},"G201":{"version":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders-paths.dot","blob_short12":"7c627da4c812","sha256_short12":"ea9aaf8bb44f","bytes":116257,"LF":120},"sample":{"source":"E201","lines":[228,267],"sha256_short12":"1ae94e932a37"},"count":40}}
source_versions:
  C271: {"path":"agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md","commit_short12":"d2e3f4811b40","blob_short12":"aae41fc5e242","sha256_short12":"c8c3239d5f69","bytes":74176,"LF":421,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"C271","lines":[7,16],"sha256_short12":"a9e32e6da730"},"identity_hint":"authored_by: MYOS2-LEAD-002-CODEX-DESIGN-201"}
  R200: {"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md","commit_short12":"d2e3f4811b40","blob_short12":"9371b610718c","sha256_short12":"6690f2d0078e","bytes":30060,"LF":241,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"R200","lines":[5,10],"sha256_short12":"f11a61d6380c"},"identity_hint":"produced_by: MYOS2-A-X15"}
  CP200: {"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-byte-case-mapping200-reviewed-count-page-orders201.md","commit_short12":"d2e3f4811b40","blob_short12":"8a9f2626400b","sha256_short12":"c6187e4aceb2","bytes":10021,"LF":173,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"CP200","lines":[5,10],"sha256_short12":"f11a61d6380c"},"identity_hint":"produced_by: MYOS2-A-X15"}
  BO: {"path":"mykernel/include/linux/kernel/bitops.h","commit_short12":"a039d9803ade","blob_short12":"4b867c99cee0","sha256_short12":"32c38d217ce8","bytes":8259,"LF":314,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"BO","lines":[1,3],"sha256_short12":"d5e18cf33a7c"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 */"}
  GO: {"path":"mykernel/include/linux/kernel/asm-generic/getorder.h","commit_short12":"a039d9803ade","blob_short12":"af126779d473","sha256_short12":"caa81c81ecff","bytes":1292,"LF":48,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"GO","lines":[1,3],"sha256_short12":"0924f0a117b4"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 */"}
  HC: {"path":"mykernel/include/linux/kernel/ctype.h","commit_short12":"a039d9803ade","blob_short12":"52d748164a42","sha256_short12":"378d9d2301fc","bytes":1990,"LF":77,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"HC","lines":[1,3],"sha256_short12":"22cce77bcc4f"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 */"}
  STR: {"path":"mykernel/include/linux/lib/string_helpers.h","commit_short12":"a039d9803ade","blob_short12":"a10a8655652a","sha256_short12":"15050fe0cfb0","bytes":3681,"LF":141,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"STR","lines":[1,3],"sha256_short12":"65b1a9b19a1f"},"identity_hint":"/* SPDX-License-Identifier: GPL-2.0 */"}
  OPTT: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"a039d9803ade","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"OPTT","lines":[1,3],"sha256_short12":"5430ef700f75"},"identity_hint":"set(PROMPT \"======>>>\")"}
  OPTH: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"e8e60cd19540","blob_short12":"69f129d529fe","sha256_short12":"fb42dce04a4a","bytes":2546,"LF":78,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"OPTH","lines":[1,3],"sha256_short12":"5430ef700f75"},"identity_hint":"set(PROMPT \"======>>>\")"}
  OPTM: {"path":"mykernel/scripts/options_flags.cmake","commit_short12":"265f8a5a04cd","blob_short12":"6019436417ad","sha256_short12":"67d64e8ae02f","bytes":2658,"LF":84,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"OPTM","lines":[1,3],"sha256_short12":"5430ef700f75"},"identity_hint":"set(PROMPT \"======>>>\")"}
  PANT: {"path":"mykernel/debug/panic.c","commit_short12":"a039d9803ade","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"PANT","lines":[1,3],"sha256_short12":"5d6ca1fc27ea"},"identity_hint":"// SPDX-License-Identifier: GPL-2.0-only"}
  PANH: {"path":"mykernel/debug/panic.c","commit_short12":"e8e60cd19540","blob_short12":"a66882bf491d","sha256_short12":"45f2862ffa29","bytes":6476,"LF":213,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"PANH","lines":[1,3],"sha256_short12":"5d6ca1fc27ea"},"identity_hint":"// SPDX-License-Identifier: GPL-2.0-only"}
  PANM: {"path":"mykernel/debug/panic.c","commit_short12":"265f8a5a04cd","blob_short12":"2e9d5b195559","sha256_short12":"08104a5fa836","bytes":6472,"LF":213,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"PANM","lines":[1,3],"sha256_short12":"5d6ca1fc27ea"},"identity_hint":"// SPDX-License-Identifier: GPL-2.0-only"}
  C270: {"path":"agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md","commit_short12":"42ee771ca3c9","blob_short12":"afa611779a12","sha256_short12":"d46c0d78c55d","bytes":59431,"LF":359,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"C270","lines":[7,16],"sha256_short12":"807a600db09f"},"identity_hint":"authored_by: MYOS2-LEAD-002-CODEX-DESIGN-200"}
  WO: {"path":"agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md","commit_short12":"42ee771ca3c9","blob_short12":"ddc6117ded77","sha256_short12":"199d80aca4e3","bytes":90690,"LF":610,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"WO","lines":[1,12],"sha256_short12":"d4390a3c7927"},"identity_hint":"produced_by: \"newest gpt6\""}
  CO: {"path":"agent-workspace/conventions.md","commit_short12":"42ee771ca3c9","blob_short12":"ca21465d1319","sha256_short12":"78cf52c177ed","bytes":6041,"LF":63,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"CO","lines":[1,3],"sha256_short12":"9ce39a0b136b"},"identity_hint":"# 写入公约与共享词汇表（每个 agent 会话开工前必读，违反=产出作废）"}
  PRO: {"path":"agent-workspace/tasks/00-gpt-task-protocol-v2.md","commit_short12":"42ee771ca3c9","blob_short12":"ebb0e304cf48","sha256_short12":"3a38f239f4a8","bytes":10239,"LF":117,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"PRO","lines":[1,12],"sha256_short12":"8fa7479bb103"},"identity_hint":"# GPT 任务反编造协议 v2（所有派给 ChatGPT Pro 的任务共用；任务书只引用本文件，不重复；与任务书冲突时以本协议为准）"}
  RETRY: {"path":"agent-workspace/lead/MYOS2-LEAD-002/63-github-write-retry-and-readback.md","commit_short12":"42ee771ca3c9","blob_short12":"2dd70d822b3b","sha256_short12":"a60f26834a71","bytes":6281,"LF":79,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"RETRY","lines":[1,12],"sha256_short12":"34a2788979cc"},"identity_hint":"produced_by: unknown"}
  M200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md","commit_short12":"1e3cea1b4afd","blob_short12":"f36d4239356d","sha256_short12":"2c7bf8284b4c","bytes":114508,"LF":273,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"M200","lines":[7,16],"sha256_short12":"630ef82d2dec"},"identity_hint":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-60\""}
  S200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping.md","commit_short12":"1e3cea1b4afd","blob_short12":"4f12482a9800","sha256_short12":"907a0e615548","bytes":34517,"LF":172,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"S200","lines":[7,16],"sha256_short12":"630ef82d2dec"},"identity_hint":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-60\""}
  F200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml","commit_short12":"1e3cea1b4afd","blob_short12":"dd25840500d2","sha256_short12":"b8e75a2f1d6c","bytes":297396,"LF":1184,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"F200","lines":[7,16],"sha256_short12":"630ef82d2dec"},"identity_hint":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-60\""}
  G200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping-paths.dot","commit_short12":"1e3cea1b4afd","blob_short12":"ae0aa0c50e9f","sha256_short12":"a3f841747555","bytes":52373,"LF":85,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"G200","lines":[8,17],"sha256_short12":"31a76209b82c"},"identity_hint":"// authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-60\""}
  D200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml","commit_short12":"1e3cea1b4afd","blob_short12":"beebd5fe6c80","sha256_short12":"6668aecdfb02","bytes":67022,"LF":166,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"D200","lines":[7,16],"sha256_short12":"630ef82d2dec"},"identity_hint":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-60\""}
  E200: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md","commit_short12":"1e3cea1b4afd","blob_short12":"9277d8eaa2a2","sha256_short12":"adf51c36839b","bytes":62434,"LF":195,"version_state":"FIXED_GIT_OBJECT","identity_or_file_header":{"source":"E200","lines":[7,16],"sha256_short12":"630ef82d2dec"},"identity_hint":"authored_by: \"MYOS2-LEAD-002-CODEX-EXEC-60\""}
  F201: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/facts-and-boundaries.yaml","commit_short12":null,"blob_short12":"570e3d7344a4","sha256_short12":"d00dcf8acbfa","bytes":210686,"LF":301,"version_state":"FROZEN_201_CANDIDATE","identity_or_file_header":{"source":"F201","lines":[7,16],"sha256_short12":"e77e51e3fa13"},"identity_hint":"MYOS2-LEAD-002-CODEX-EXEC-61"}
  G201: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders-paths.dot","commit_short12":null,"blob_short12":"7c627da4c812","sha256_short12":"ea9aaf8bb44f","bytes":116257,"LF":120,"version_state":"FROZEN_201_CANDIDATE","identity_or_file_header":{"source":"G201","lines":[7,16],"sha256_short12":"3a6f9ee3df40"},"identity_hint":"MYOS2-LEAD-002-CODEX-EXEC-61"}
  E201: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/evidence.md","commit_short12":null,"blob_short12":"a01d85175d5a","sha256_short12":"546fb01c41e4","bytes":62183,"LF":279,"version_state":"FROZEN_201_CANDIDATE","identity_or_file_header":{"source":"E201","lines":[8,17],"sha256_short12":"e77e51e3fa13"},"identity_hint":"MYOS2-LEAD-002-CODEX-EXEC-61"}
  S201: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/kernel-count-page-orders.md","commit_short12":null,"blob_short12":"982d0c7273ea","sha256_short12":"6c8e8109fda9","bytes":32895,"LF":260,"version_state":"FROZEN_201_CANDIDATE","identity_or_file_header":{"source":"S201","lines":[8,17],"sha256_short12":"e77e51e3fa13"},"identity_hint":"MYOS2-LEAD-002-CODEX-EXEC-61"}
  D201: {"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-count-page-orders-201/deferred-findings.yaml","commit_short12":null,"blob_short12":"3275c3664b30","sha256_short12":"54578677248f","bytes":55956,"LF":174,"version_state":"FROZEN_201_CANDIDATE","identity_or_file_header":{"source":"D201","lines":[7,16],"sha256_short12":"e77e51e3fa13"},"identity_hint":"MYOS2-LEAD-002-CODEX-EXEC-61"}
direct_source_uses:
  - {"use":"271 固定交付范围与同轮文件","source":"C271","lines":[75,86],"sha256_short12":"5ffe89800545"}
  - {"use":"作者、独审、发表的工序和权限","source":"WO","lines":[604,607],"sha256_short12":"0f80b00e26a7"}
  - {"use":"阶段 2 许可","source":"WO","lines":[574,574],"sha256_short12":"c21fbfce9a6a"}
  - {"use":"启动自检原句","source":"CO","lines":[6,6],"sha256_short12":"35a326e1d050"}
  - {"use":"P2 标题、定义体和四窗分类","source":"PRO","lines":[22,32],"sha256_short12":"9b2b2a2f6711"}
  - {"use":"P9 条目和本轮静态自检边界","source":"PRO","lines":[76,91],"sha256_short12":"460f161af7c1"}
  - {"use":"P11–P13 输入和署名","source":"PRO","lines":[100,117],"sha256_short12":"b192a50b93e4"}
  - {"use":"远端动作异常由唯一发表人按原流程核实；作者未尝试写入","source":"RETRY","lines":[51,79],"sha256_short12":"3500dfa125ab"}
  - {"use":"compiler_flags 金丝雀 time","source":"OPTT","lines":[32,32],"sha256_short12":"eaff0a1510e6"}
  - {"use":"compiler_flags 金丝雀 historical_source_master","source":"OPTH","lines":[32,32],"sha256_short12":"7d1829eaf4fa"}
  - {"use":"compiler_flags 金丝雀 direct_master","source":"OPTM","lines":[32,32],"sha256_short12":"eaff0a1510e6"}
  - {"use":"panic_cpu 金丝雀 time","source":"PANT","lines":[79,79],"sha256_short12":"fbc05cdd7f27"}
  - {"use":"panic_cpu 金丝雀 historical_source_master","source":"PANH","lines":[79,79],"sha256_short12":"274d8814828a"}
  - {"use":"panic_cpu 金丝雀 direct_master","source":"PANM","lines":[79,79],"sha256_short12":"fbc05cdd7f27"}
  - {"use":"G00 的正式固定同轮三件 contract","source":"C271","lines":[1,16],"sha256_short12":"a07eca7c008d"}
  - {"use":"G00 的正式固定同轮三件 review","source":"R200","lines":[1,16],"sha256_short12":"0afd78428e6e"}
  - {"use":"G00 的正式固定同轮三件 checkpoint","source":"CP200","lines":[1,16],"sha256_short12":"ccd9c02afaae"}
  - {"use":"200/271 正式发表的 15 项起点标记","source":"CP200","lines":[106,122],"sha256_short12":"e4319435cb05"}
  - {"use":"200/271 同轮设计时须为零的标记","source":"CP200","lines":[124,173],"sha256_short12":"db82b6ecc9b2"}
  - {"use":"200 独立原署、后台认证与 X15 发表人","source":"R200","lines":[98,107],"sha256_short12":"7a625ed15999"}
  - {"use":"200 外层采纳及作者、独审、设计和发表人","source":"R200","lines":[53,62],"sha256_short12":"d41be5b43b43"}
  - {"use":"200 五处已签闭原文","source":"R200","lines":[225,229],"sha256_short12":"7194b58ddbe9"}
  - {"use":"四个 R200 独审原文及判闭条件","source":"R200","lines":[231,239],"sha256_short12":"5f7233a6b233"}
  - {"use":"上一窗正式检查点停在 201 作者之前","source":"CP200","lines":[98,104],"sha256_short12":"7110dc2b7f8f"}
  - {"use":"当前 Q1 正式标签","source":"E201","lines":[133,133],"sha256_short12":"bee0b4c1f785"}
  - {"use":"当前 Q1 成品实际原窗","source":"E201","lines":[135,136],"sha256_short12":"ba1ec8074eb4"}
  - {"use":"当前 Q1 固定源码定义体","source":"BO","lines":[44,45],"sha256_short12":"ba1ec8074eb4"}
  - {"use":"当前 Q1 固定声明","source":"BO","lines":[40,41],"sha256_short12":"94c4417c7255"}
  - {"use":"当前 Q2 正式标签","source":"E201","lines":[143,143],"sha256_short12":"c18f086d3316"}
  - {"use":"当前 Q2 成品实际原窗","source":"E201","lines":[145,148],"sha256_short12":"9f0f0ae81f7b"}
  - {"use":"当前 Q2 固定源码定义体","source":"BO","lines":[166,169],"sha256_short12":"9f0f0ae81f7b"}
  - {"use":"当前 Q2 固定声明","source":"BO","lines":[164,165],"sha256_short12":"c1b9af7cc103"}
  - {"use":"当前 Q3 正式标签","source":"E201","lines":[155,155],"sha256_short12":"7fda061304a7"}
  - {"use":"当前 Q3 成品实际原窗","source":"E201","lines":[157,159],"sha256_short12":"e3cf313cb6a7"}
  - {"use":"当前 Q3 固定源码定义体","source":"BO","lines":[180,182],"sha256_short12":"e3cf313cb6a7"}
  - {"use":"当前 Q3 固定声明","source":"BO","lines":[178,179],"sha256_short12":"bb24055df49d"}
  - {"use":"当前 Q4 正式标签","source":"E201","lines":[166,166],"sha256_short12":"e1c1080acf79"}
  - {"use":"当前 Q4 成品实际原窗","source":"E201","lines":[168,171],"sha256_short12":"0509bf698041"}
  - {"use":"当前 Q4 固定源码定义体","source":"GO","lines":[40,43],"sha256_short12":"0509bf698041"}
  - {"use":"当前 Q4 固定声明","source":"GO","lines":[29,30],"sha256_short12":"d106e0cd16ca"}
  - {"use":"P6 自检原规则","source":"PRO","lines":[55,65],"sha256_short12":"f3b00d9d6555"}
  - {"use":"200 self_check 实测原字段","source":"M200","lines":[48,48],"sha256_short12":"0e8543609eb8"}
  - {"use":"200 P6_basis 的规则指针","source":"M200","lines":[49,49],"sha256_short12":"c38e20a77889"}
  - {"use":"原 P6_basis 直接指向的固定规则","source":"PRO","lines":[55,65],"sha256_short12":"f3b00d9d6555"}
  - {"use":"两图样本导航是图数据段","source":"M200","lines":[215,223],"sha256_short12":"b58910340eab"}
  - {"use":"证据和两图的原成品版本","source":"M200","lines":[209,213],"sha256_short12":"d5c83c4c404f"}
  - {"use":"R200-02 原具名退回","source":"R200","lines":[235,235],"sha256_short12":"705bfad82f4c"}
  - {"use":"200 采用及实读用途的原字段","source":"M200","lines":[50,50],"sha256_short12":"a2495db65462"}
  - {"use":"200 首次 G00 原字段","source":"M200","lines":[51,52],"sha256_short12":"07c209bb9151"}
  - {"use":"R200-03 原具名退回","source":"R200","lines":[237,237],"sha256_short12":"63295df35f57"}
  - {"use":"私有原账的可披露指针","source":"C270","lines":[345,345],"sha256_short12":"978ec9eda018"}
  - {"use":"200 实测 P6 Q1 old_label","source":"E200","lines":[66,66],"sha256_short12":"70cc9f2da34f"}
  - {"use":"200 实测 P6 Q1 old_quote","source":"E200","lines":[68,69],"sha256_short12":"6451e7fb9316"}
  - {"use":"200 实测 P6 Q1 fixed_quote","source":"HC","lines":[57,58],"sha256_short12":"6451e7fb9316"}
  - {"use":"200 实测 P6 Q1 fixed_declaration","source":"HC","lines":[55,56],"sha256_short12":"4aedb7d54620"}
  - {"use":"200 实测 P6 Q2 old_label","source":"E200","lines":[76,76],"sha256_short12":"aa47dde07da5"}
  - {"use":"200 实测 P6 Q2 old_quote","source":"E200","lines":[78,79],"sha256_short12":"9faf26713b8a"}
  - {"use":"200 实测 P6 Q2 fixed_quote","source":"HC","lines":[51,52],"sha256_short12":"9faf26713b8a"}
  - {"use":"200 实测 P6 Q2 fixed_declaration","source":"HC","lines":[49,50],"sha256_short12":"66a46e2482bb"}
  - {"use":"200 实测 P6 Q3 old_label","source":"E200","lines":[86,86],"sha256_short12":"a47f42ba9acf"}
  - {"use":"200 实测 P6 Q3 old_quote","source":"E200","lines":[88,90],"sha256_short12":"aab16304bda8"}
  - {"use":"200 实测 P6 Q3 fixed_quote","source":"STR","lines":[95,97],"sha256_short12":"aab16304bda8"}
  - {"use":"200 实测 P6 Q3 fixed_declaration","source":"STR","lines":[93,94],"sha256_short12":"71b38095a310"}
  - {"use":"200 实测 P6 Q4 old_label","source":"E200","lines":[97,97],"sha256_short12":"79d23505ecde"}
  - {"use":"200 实测 P6 Q4 old_quote","source":"E200","lines":[99,101],"sha256_short12":"4b62ee3fd4b6"}
  - {"use":"200 实测 P6 Q4 fixed_quote","source":"STR","lines":[102,104],"sha256_short12":"4b62ee3fd4b6"}
  - {"use":"200 实测 P6 Q4 fixed_declaration","source":"STR","lines":[100,101],"sha256_short12":"6f1b5fe138ac"}
  - {"use":"200 全件文字实数所据原署 M200","source":"M200","lines":[7,16],"sha256_short12":"630ef82d2dec"}
  - {"use":"200 全件文字实数所据原署 S200","source":"S200","lines":[7,16],"sha256_short12":"630ef82d2dec"}
  - {"use":"200 全件文字实数所据原署 F200","source":"F200","lines":[7,16],"sha256_short12":"630ef82d2dec"}
  - {"use":"200 全件文字实数所据原署 G200","source":"G200","lines":[8,17],"sha256_short12":"31a76209b82c"}
  - {"use":"200 全件文字实数所据原署 D200","source":"D200","lines":[7,16],"sha256_short12":"630ef82d2dec"}
  - {"use":"200 全件文字实数所据原署 E200","source":"E200","lines":[7,16],"sha256_short12":"630ef82d2dec"}
  - {"use":"原合同暂停及恢复条件","source":"C271","lines":[409,421],"sha256_short12":"af40da8770e7"}
  - {"use":"上一窗检查点","source":"CP200","lines":[98,104],"sha256_short12":"7110dc2b7f8f"}
  - {"use":"200 具名裁定及原署","source":"R200","lines":[82,90],"sha256_short12":"709bb0ec4c63"}
  - {"use":"201 本件原署和版本 S201","source":"S201","lines":[8,17],"sha256_short12":"e77e51e3fa13"}
  - {"use":"201 本件原署和版本 F201","source":"F201","lines":[7,16],"sha256_short12":"e77e51e3fa13"}
  - {"use":"201 本件原署和版本 G201","source":"G201","lines":[7,16],"sha256_short12":"3a6f9ee3df40"}
  - {"use":"201 本件原署和版本 D201","source":"D201","lines":[7,16],"sha256_short12":"e77e51e3fa13"}
  - {"use":"201 本件原署和版本 E201","source":"E201","lines":[8,17],"sha256_short12":"e77e51e3fa13"}
  - {"use":"R200-01 原范围","source":"R200","lines":[233,233],"sha256_short12":"d9d6df141e07"}
  - {"use":"R200-04 原范围","source":"R200","lines":[239,239],"sha256_short12":"f7e70c22ec6f"}
  - {"use":"R200-01 两路槽位修订","source":"F201","lines":[35,35],"sha256_short12":"2fa54614eeb0"}
  - {"use":"R200-04 旧声明和原窗修订","source":"E201","lines":[270,270],"sha256_short12":"921878721e6f"}
  - {"use":"YAML 图 40 笔","source":"E201","lines":[181,220],"sha256_short12":"224126518cb5"}
  - {"use":"本图成品的逐边取样","source":"E201","lines":[181,220],"sha256_short12":"224126518cb5"}
  - {"use":"DOT 图 40 笔","source":"E201","lines":[228,267],"sha256_short12":"1ae94e932a37"}
  - {"use":"本图成品的逐边取样","source":"E201","lines":[228,267],"sha256_short12":"1ae94e932a37"}
  - {"use":"49 个原闭合与具名签闭","source":"D201","lines":[68,116],"sha256_short12":"66208b27d67f"}
  - {"use":"4 个待判闭原 ID","source":"D201","lines":[118,121],"sha256_short12":"2221798b4b6f"}
  - {"use":"50 项历史技术待证","source":"D201","lines":[123,172],"sha256_short12":"4a8d0f2d9bc8"}
  - {"use":"本批新增待证","source":"D201","lines":[174,174],"sha256_short12":"c6c452515dd3"}
  - {"use":"协议计数规则","source":"PRO","lines":[55,65],"sha256_short12":"f3b00d9d6555"}
  - {"use":"Q1 标签","source":"E201","lines":[133,133],"sha256_short12":"bee0b4c1f785"}
  - {"use":"Q1 成品原窗","source":"E201","lines":[135,136],"sha256_short12":"ba1ec8074eb4"}
  - {"use":"get_bitmask_order 固定源码","source":"BO","lines":[44,45],"sha256_short12":"ba1ec8074eb4"}
  - {"use":"Q2 标签","source":"E201","lines":[143,143],"sha256_short12":"c18f086d3316"}
  - {"use":"Q2 成品原窗","source":"E201","lines":[145,148],"sha256_short12":"9f0f0ae81f7b"}
  - {"use":"get_count_order 固定源码","source":"BO","lines":[166,169],"sha256_short12":"9f0f0ae81f7b"}
  - {"use":"Q3 标签","source":"E201","lines":[155,155],"sha256_short12":"7fda061304a7"}
  - {"use":"Q3 成品原窗","source":"E201","lines":[157,159],"sha256_short12":"e3cf313cb6a7"}
  - {"use":"get_count_order_long 固定源码","source":"BO","lines":[180,182],"sha256_short12":"e3cf313cb6a7"}
  - {"use":"Q4 标签","source":"E201","lines":[166,166],"sha256_short12":"e1c1080acf79"}
  - {"use":"Q4 成品原窗","source":"E201","lines":[168,171],"sha256_short12":"0509bf698041"}
  - {"use":"get_order 固定源码","source":"GO","lines":[40,43],"sha256_short12":"0509bf698041"}
  - {"use":"旧索引实测字段","source":"M200","lines":[48,48],"sha256_short12":"0e8543609eb8"}
  - {"use":"旧规则字段","source":"M200","lines":[49,49],"sha256_short12":"c38e20a77889"}
  - {"use":"P6 原规则","source":"PRO","lines":[55,65],"sha256_short12":"f3b00d9d6555"}
  - {"use":"旧索引的成品版本与图取数入口","source":"M200","lines":[209,223],"sha256_short12":"b88874720a32"}
  - {"use":"旧事实图 32 笔","source":"E200","lines":[114,145],"sha256_short12":"881558f3433e"}
  - {"use":"旧 DOT 图 32 笔","source":"E200","lines":[154,185],"sha256_short12":"5c8fff53da7d"}
  - {"use":"旧标签","source":"E200","lines":[66,66],"sha256_short12":"70cc9f2da34f"}
  - {"use":"旧成品原窗","source":"E200","lines":[68,69],"sha256_short12":"6451e7fb9316"}
  - {"use":"固定定义体","source":"HC","lines":[57,58],"sha256_short12":"6451e7fb9316"}
  - {"use":"旧标签","source":"E200","lines":[76,76],"sha256_short12":"aa47dde07da5"}
  - {"use":"旧成品原窗","source":"E200","lines":[78,79],"sha256_short12":"9faf26713b8a"}
  - {"use":"固定定义体","source":"HC","lines":[51,52],"sha256_short12":"9faf26713b8a"}
  - {"use":"旧标签","source":"E200","lines":[86,86],"sha256_short12":"a47f42ba9acf"}
  - {"use":"旧成品原窗","source":"E200","lines":[88,90],"sha256_short12":"aab16304bda8"}
  - {"use":"固定定义体","source":"STR","lines":[95,97],"sha256_short12":"aab16304bda8"}
  - {"use":"旧标签","source":"E200","lines":[97,97],"sha256_short12":"79d23505ecde"}
  - {"use":"旧成品原窗","source":"E200","lines":[99,101],"sha256_short12":"4b62ee3fd4b6"}
  - {"use":"固定定义体","source":"STR","lines":[102,104],"sha256_short12":"4b62ee3fd4b6"}
  - {"use":"旧索引 personal_guidance 原用途","source":"M200","lines":[50,50],"sha256_short12":"a2495db65462"}
  - {"use":"旧首次 G00 状态与时点","source":"M200","lines":[51,52],"sha256_short12":"07c209bb9151"}
  - {"use":"R200-03 退回原件","source":"R200","lines":[237,237],"sha256_short12":"63295df35f57"}
  - {"use":"私有位置披露约定","source":"C270","lines":[345,345],"sha256_short12":"978ec9eda018"}
  - {"use":"阶段 2 授权原句","source":"WO","lines":[574,574],"sha256_short12":"c21fbfce9a6a"}
  - {"use":"本批验收与技术边界","source":"C271","lines":[417,419],"sha256_short12":"00f0704733c1"}
---

# 第 201 批作者交付索引

第 201 批覆盖元素计数和字节页阶，作者为 MYOS2-LEAD-002-CODEX-EXEC-61。271 的原设计署名和 X15 发表记录保留。现行发表责任由 X16 承接。
首次 G00 为 PASS，取回时间为 2026-12-15T11:24:11+08:00。作者待 X16 发表后亲自完成 G04，再交独审。 [原合同暂停及恢复条件](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L409-L421) [上一窗检查点](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-15-byte-case-mapping200-reviewed-count-page-orders201.md#L98-L104) [200 具名裁定及原署](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md#L82-L90) [正式发令原评](https://github.com/08822407d/MyOS2/pull/17#issuecomment-7705856268)

## 六件与如何读取

MANIFEST.md 是本索引。其余五件版本如下，均为本次实际冻结的候选。

| 文件 | 内容 | 字节 | LF | Git Blob 短 12 | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- |
| [kernel-count-page-orders.md](kernel-count-page-orders.md) | 两张逐案分表、逐入口和逐模式汇总及位宽和页边界 | 32895 | 260 | 982d0c7273ea | 6c8e8109fda9 |
| [facts-and-boundaries.yaml](facts-and-boundaries.yaml) | 独立逐案模型、事实图和 R200-01 | 210686 | 301 | 570e3d7344a4 | d00dcf8acbfa |
| [kernel-count-page-orders-paths.dot](kernel-count-page-orders-paths.dot) | 原文本可独立解析的有向图和逐边坐标 | 116257 | 120 | 7c627da4c812 | ea9aaf8bb44f |
| [deferred-findings.yaml](deferred-findings.yaml) | 历史状态、四项待独审及运行待证 | 55956 | 174 | 3275c3664b30 | 54578677248f |
| [evidence.md](evidence.md) | 正式原窗、两图取样及 R200-04 | 62183 | 279 | a01d85175d5a | 546fb01c41e4 |


四项历史勘误均待独立判闭。 [R200-01 两路槽位修订](facts-and-boundaries.yaml#L35) [R200-04 旧声明和原窗修订](evidence.md#L270)

两图各有 40 笔独立取样，覆盖四个指定坐标及每坐标十条边。 [YAML 图 40 笔](evidence.md#L181-L220) [DOT 图 40 笔](evidence.md#L228-L267)

作者冻结时台账为 49 已闭文档、4 待独审文档、51 技术待证。 [49 个原闭合与具名签闭](deferred-findings.yaml#L68-L116) [4 个待判闭原 ID](deferred-findings.yaml#L118-L121) [50 项历史技术待证](deferred-findings.yaml#L123-L172) [本批新增待证](deferred-findings.yaml#L174)

## 本批 P6

全六件标签 0、0、0、0、0、4，共 4/4/0。标签、成品窗口和固定定义体逐项定位。 [协议计数规则](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65)

| 窗 | 成品标签 | 成品原窗 | 固定定义体 |
| --- | --- | --- | --- |
| Q1 | [Q1 标签](evidence.md#L133) | [Q1 成品原窗](evidence.md#L135-L136) | [get_bitmask_order 固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L44-L45) |
| Q2 | [Q2 标签](evidence.md#L143) | [Q2 成品原窗](evidence.md#L145-L148) | [get_count_order 固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L166-L169) |
| Q3 | [Q3 标签](evidence.md#L155) | [Q3 成品原窗](evidence.md#L157-L159) | [get_count_order_long 固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/bitops.h#L180-L182) |
| Q4 | [Q4 标签](evidence.md#L166) | [Q4 成品原窗](evidence.md#L168-L171) | [get_order 固定源码](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/asm-generic/getorder.h#L40-L43) |

## 历史勘误 R200-02

CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-02 等待独审。
从 200 索引的 self_check 实测值重回全部成品，按交付次序分别实数。其 P6_basis 给出计数规则，两张图的样本位置有独立用途。 [旧索引实测字段](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L48) [旧规则字段](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L49) [P6 原规则](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/tasks/00-gpt-task-protocol-v2.md#L55-L65) [旧索引的成品版本与图取数入口](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L209-L223) [旧事实图 32 笔](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L114-L145) [旧 DOT 图 32 笔](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L154-L185)

| 200 成品 | 提交短 12 | Blob 短 12 | SHA-256 短 12 | 字节 | LF | 实数标签 |
| --- | --- | --- | --- | --- | --- | --- |
| [MANIFEST.md](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md) | 1e3cea1b4afd | f36d4239356d | 2c7bf8284b4c | 114508 | 273 | 0 |
| [kernel-byte-case-mapping.md](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping.md) | 1e3cea1b4afd | 4f12482a9800 | 907a0e615548 | 34517 | 172 | 0 |
| [facts-and-boundaries.yaml](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/facts-and-boundaries.yaml) | 1e3cea1b4afd | dd25840500d2 | b8e75a2f1d6c | 297396 | 1184 | 0 |
| [kernel-byte-case-mapping-paths.dot](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/kernel-byte-case-mapping-paths.dot) | 1e3cea1b4afd | ae0aa0c50e9f | a3f841747555 | 52373 | 85 | 0 |
| [deferred-findings.yaml](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/deferred-findings.yaml) | 1e3cea1b4afd | beebd5fe6c80 | 6668aecdfb02 | 67022 | 166 | 0 |
| [evidence.md](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md) | 1e3cea1b4afd | 9277d8eaa2a2 | adf51c36839b | 62434 | 195 | 4 |

| 200 窗 | 符号 | 原标签 | 原窗 | 固定源码 | 字节／TAB／LF | SHA-256 短 12 |
| --- | --- | --- | --- | --- | --- | --- |
| Q1 | __toupper | [旧标签](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L66) | [旧成品原窗](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L68-L69) | [固定定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L57-L58) | 44／4／2 | 6451e7fb9316 |
| Q2 | __tolower | [旧标签](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L76) | [旧成品原窗](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L78-L79) | [固定定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/kernel/ctype.h#L51-L52) | 44／4／2 | 9faf26713b8a |
| Q3 | string_upper | [旧标签](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L86) | [旧成品原窗](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L88-L90) | [固定定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h#L95-L97) | 54／7／3 | aab16304bda8 |
| Q4 | string_lower | [旧标签](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L97) | [旧成品原窗](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/evidence.md#L99-L101) | [固定定义体](https://github.com/08822407d/MyOS2/blob/a039d9803ade/mykernel/include/linux/lib/string_helpers.h#L102-L104) | 54／7／3 | 4b62ee3fd4b6 |

## 历史勘误 R200-03

CORE-KERNEL-BYTE-CASE-MAPPING-200::R200-03 等待独审。
从 200 作者原用的逻辑名 read-ledger.json 复得 SHA-256 短 12 d6d728783ccd、21743 字节、581 LF。L2–7 为原作者及要求数，L8–317 为 28 项。L10–18 的工作令范围为 1–610。0–15 是 16 项项目规范。16–20 是 MA 配套，21–24 是 Mne 局部，25–27 为审阅包与全文。L186–194 定位采用发布，L307–315 定位全文，L580 为采用范围。MyOS2 本项目采用 1.1-r10.359。历史读取时间为每组 captured_local_mtime，200 作者首次 G00 另记。 [旧索引 personal_guidance 原用途](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L50) [旧首次 G00 状态与时点](https://github.com/08822407d/MyOS2/blob/1e3cea1b4afd/agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-byte-case-mapping-200/MANIFEST.md#L51-L52) [R200-03 退回原件](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BYTE-CASE-MAPPING-200-review.md#L237) [私有位置披露约定](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/270-kernel-byte-case-mapping-contract.md#L345)

| 200 原账组 | 原字段行 | 时点原行 | captured_local_mtime（上海时间） |
| --- | --- | --- | --- |
| 0–0 | L320–325 | L325 | 2026-12-14T23:20:56.788236+08:00 |
| 1–3 | L328–333 | L333 | 2026-12-14T23:20:56.807853+08:00 |
| 4–7 | L336–341 | L341 | 2026-12-14T23:20:56.825553+08:00 |
| 8–11 | L344–349 | L349 | 2026-12-14T23:20:56.841525+08:00 |
| 12–15 | L352–357 | L357 | 2026-12-14T23:20:56.860968+08:00 |
| 16–20 | L360–365 | L365 | 2026-12-14T23:20:56.879088+08:00 |
| 21–24 | L368–373 | L373 | 2026-12-14T23:20:56.895947+08:00 |
| 25–26 | L376–381 | L381 | 2026-12-14T23:20:56.915147+08:00 |
| 27–27 | L384–389 | L389 | 2026-12-14T23:20:56.932659+08:00 |

## 本批边界

阶段 2 仅用固定源码、原始字节与普通值。完整本地 P9、项目程序及脚本、预处理、编译链接、Graphviz、VM、真实 I/O、安全测试和项目运行均为 NOT_RUN。 [阶段 2 授权原句](https://github.com/08822407d/MyOS2/blob/42ee771ca3c9/agent-workspace/lead/MYOS2-LEAD-002/00-work-order.md#L574) [本批验收与技术边界](https://github.com/08822407d/MyOS2/blob/d2e3f4811b40/agent-workspace/lead/MYOS2-LEAD-002/271-kernel-count-page-orders-contract.md#L417-L419)

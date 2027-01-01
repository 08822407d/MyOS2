---
task_id: "MYOS2-LEAD-002-CORE-CHECK-01"
track_id: "MYOS2-LEAD-002"
followup_id: "CORE-KERNEL-LIST-RANGE-DEQUEUE-216"
batch: 216
record_type: "author_source_analysis"
evidence_class: "阶段 2 固定源码、普通有效队列与原件字节"
produced_by: "gpt-6.2-sol"
authored_by: "MYOS2-LEAD-002-CODEX-EXEC-76"
author_task_id: "01a28f92-1e91-7df3-a458-69e8cd9f1aec"
client_model: "gpt-6.2-sol"
client_reasoning_effort: "max"
model_per_owner: "gpt-6.2-sol / max"
backend_attestation: "UNATTESTED"
publication_assignment: "MYOS2-A-X16"
subscription: "existing"
date: "2026-12-20"
date_timezone: "Asia/Shanghai"
base_snapshot: "refs/remotes/origin/time @ a039d9803ade（短12）"
lead_release_short12: "10d0cab62e60"
exec_parent_short12: "db74f81d30f9"
status: "AUTHOR_FROZEN_PENDING_PUBLICATION"
phase: 2
full_local_P9: "NOT_RUN"
project_runtime: "NOT_RUN"
actual_G04: "PENDING_POST_PUBLICATION"
mainline_acceptance: "PENDING"
technical_scope: "固定源码及普通有效对象的纸面模型"
open_questions: ["六项补正待独审；第 215 批原判 R211-02 / D00-211 的签闭是历史。","66 项技术待证按各原登记重开。U216-01 需同一次队列操作的可信原始观察及对应授权。"]
source_uses: {"结构与条件选择":[{"$window":"DT:8-16"},{"$window":"TD:8-11"},{"$window":"TYP:46-46"},{"$window":"TYP:105-105"},{"$window":"DL:22-27"},{"$window":"DL:125-138"},{"$window":"DL:693-695"},{"$window":"DLC:1-2"},{"$window":"DEBUG:6-16"},{"$window":"RO:54-63"},{"$window":"CONST:5-6"}],"验证、摘链、自链、单节点移尾":[{"$window":"DL:147-152"},{"$window":"DL:160-179"},{"$window":"DL:187-197"},{"$window":"DL:219-223"},{"$window":"DL:233-238"},{"$window":"DL:253-260"},{"$window":"DL:278-283"},{"$window":"DL:366-371"}],"区间六笔、遍历及端点出队":[{"$window":"DL:378-392"},{"$window":"DM:88-91"},{"$window":"DM:340-341"},{"$window":"DL:419-423"},{"$window":"DL:633-642"},{"$window":"DL:650-660"},{"$window":"DL:668-679"},{"$window":"DL:681-690"}],"题设入口与 W/S/C、八个图坐标":[{"$window":"C286:745-789"}],"A 有值图":[{"$window":"A216:109-125"},{"$window":"A216:136-148"},{"$window":"A216:149-195"},{"$window":"A216:206-218"},{"$window":"A216:219-272"},{"$window":"A216:283-295"},{"$window":"A216:296-377"},{"$window":"A216:388-400"},{"$window":"A216:401-459"},{"$window":"A216:470-482"},{"$window":"A216:483-564"},{"$window":"A216:575-587"},{"$window":"A216:588-646"},{"$window":"A216:657-669"},{"$window":"A216:670-716"},{"$window":"A216:727-739"},{"$window":"A216:740-779"},{"$window":"A216:780-819"},{"$window":"A216:820-857"},{"$window":"A216:858-897"},{"$window":"A216:898-937"},{"$window":"A216:938-977"},{"$window":"A216:978-986"},{"$window":"A216:987-994"},{"$window":"A216:999-1011"},{"$window":"A216:1013-1062"},{"$window":"A216:1063-1112"},{"$window":"A216:1113-1162"},{"$window":"A216:1165-1177"},{"$window":"A216:1178-1217"},{"$window":"A216:1218-1257"},{"$window":"A216:1259-1271"},{"$window":"A216:1272-1311"},{"$window":"A216:1312-1350"}],"B 有值图":[{"$window":"B216:189-203"},{"$window":"B216:204-214"},{"$window":"B216:215-259"},{"$window":"B216:260-270"},{"$window":"B216:271-322"},{"$window":"B216:323-333"},{"$window":"B216:334-413"},{"$window":"B216:414-424"},{"$window":"B216:425-481"},{"$window":"B216:482-492"},{"$window":"B216:493-572"},{"$window":"B216:573-583"},{"$window":"B216:584-640"},{"$window":"B216:641-651"},{"$window":"B216:652-696"},{"$window":"B216:697-707"},{"$window":"B216:708-745"},{"$window":"B216:746-783"},{"$window":"B216:784-819"},{"$window":"B216:820-857"},{"$window":"B216:858-895"},{"$window":"B216:896-933"},{"$window":"B216:934-940"},{"$window":"B216:941-947"},{"$window":"B216:948-958"},{"$window":"B216:959-1006"},{"$window":"B216:1007-1054"},{"$window":"B216:1055-1102"},{"$window":"B216:1103-1113"},{"$window":"B216:1114-1151"},{"$window":"B216:1152-1189"},{"$window":"B216:1190-1200"},{"$window":"B216:1201-1238"},{"$window":"B216:1239-1276"}],"六项实际溯源":[{"$window":"D216:3481-3481"},{"$window":"D216:3482-3482"},{"$window":"D216:3484-3643"},{"$window":"D216:3645-3652"},{"$window":"D216:3654-3655"},{"$window":"D216:3657-3720"},{"$window":"D216:3721-3721"},{"$window":"D216:3723-3734"},{"$window":"D216:3735-3735"},{"$window":"D216:3737-3764"},{"$window":"D216:3766-3771"},{"$window":"E216:2873-2920"},{"$window":"E216:2924-2927"},{"$window":"E216:2931-2942"},{"$window":"E216:2946-2959"},{"$window":"E216:2963-2964"},{"$window":"E216:2968-3031"},{"$window":"E216:3035-3071"},{"$window":"E216:3075-3089"},{"$window":"E216:3093-3104"},{"$window":"E216:3108-3267"},{"$window":"E216:2864-2869"}],"实际用途：[普通工程调用] 真实摘首、摘尾、删除位置":[{"$window":"RT:23-25"},{"$window":"KT:347-353"},{"$window":"BINF:51-57"}],"已有专题值与去重所见位置":[{"$window":"C279:517-525"},{"$window":"C184:73-75"},{"$window":"C80:64-66"},{"$window":"C215OLD:181-183"}],"四次宏及 C02 原义":[[{"$window":"A214:919-921"},{"$window":"A214:922-924"},{"$window":"A214:956-958"},{"$window":"A214:959-961"},{"$window":"B214:885-887"},{"$window":"B214:888-890"},{"$window":"B214:922-924"},{"$window":"B214:925-927"},{"$window":"C285:931-942"},{"$window":"CT:341-361"},{"$window":"D215:4899-4899"},{"$window":"D215:4900-4900"},{"$window":"D215:4901-4901"},{"$window":"D215:4902-4902"},{"$window":"E215:4172-4172"},{"$window":"E215:4173-4173"},{"$window":"E215:4174-4174"},{"$window":"E215:4175-4175"},{"$window":"HL:118-121"},{"$window":"HT:8-10"},{"$window":"I215:183-185"},{"$window":"RO:44-52"},{"$window":"T214:1169-1169"},{"$window":"T214:1170-1170"},{"$window":"T214:1176-1176"},{"$window":"T214:1177-1177"},{"$window":"T215:361-363"},{"$window":"TD:14-17"}],[{"$window":"A215:620-633"},{"$window":"A215:978-978"},{"$window":"A215:981-981"},{"$window":"A215:982-982"},{"$window":"A215:983-983"},{"$window":"A215:987-987"},{"$window":"A215:990-990"},{"$window":"A215:991-991"},{"$window":"A215:993-993"},{"$window":"A215:995-995"},{"$window":"B215:604-617"},{"$window":"B215:947-947"},{"$window":"B215:950-950"},{"$window":"B215:951-951"},{"$window":"B215:952-952"},{"$window":"B215:956-956"},{"$window":"B215:959-959"},{"$window":"B215:960-960"},{"$window":"B215:961-961"},{"$window":"B215:963-963"},{"$window":"BDP:1266-1266"},{"$window":"C285:838-838"},{"$window":"ERR:26-39"},{"$window":"FS216:60-63"},{"$window":"GH:46-61"},{"$window":"GH:108-117"},{"$window":"GHd:159-161"},{"$window":"I215:209-209"},{"$window":"KDEV:7-12"},{"$window":"T215:349-350"}]],"六项验收逐项":[{"R214-01":{"required":"四个绑定各自从旧 A/B 入、读、返到正文、D/E 和固定宏；一致后由独审签闭。","authority":{"$window":"C286:795-806"},"prior":{"$window":"I215:184-184"}},"R214-02":{"required":"十二份各自按实际事件、状态和格核对四种投影的展示与省略差集。","authority":{"$window":"C286:808-827"},"prior":{"$window":"I215:186-203"}},"R215-01":{"required":"两图各七条旧宏与真实 bool 返回、分支和 C02 逐项独立复核。","authority":{"$window":"C286:829-843"},"prior":{"$window":"I215:207-207"}},"R215-02":{"required":"从两个函数签名、设备号及两图实参和相应返回分别复核 C02 和 W02。","authority":{"$window":"C286:845-847"},"prior":{"$window":"I215:209-209"}},"R215-03":{"required":"按两件消费实际回到 64 个原技术登记，核字段、缺键、授权、阻断与见证。","authority":{"$window":"C286:849-857"},"prior":{"$window":"I215:211-211"}},"R215-04":{"required":"从旧 T 的每句完成陈述反查两件有值源、真实原图、历史要求与本件使用位置。","authority":{"$window":"C286:859-871"},"prior":{"$window":"I215:213-213"}}}],"T215 消费处与每个有值声称":[{"$window":"T215:308-308"},{"$window":"T215:350-350"},{"$window":"T215:361-363"},[{"$window":"A213:1611-1611"},{"$window":"A213:1612-1612"},{"$window":"A213:2399-2399"},{"$window":"A213:2400-2400"},{"$window":"A213:2463-2463"},{"$window":"A213:2464-2464"},{"$window":"A213:2508-2508"},{"$window":"A213:2509-2509"},{"$window":"A213:2553-2553"},{"$window":"A213:2554-2554"},{"$window":"A213:2608-2608"},{"$window":"A213:2609-2609"},{"$window":"A213:2641-2641"},{"$window":"A213:2642-2642"},{"$window":"A213:2674-2674"},{"$window":"A213:2675-2675"},{"$window":"A213:2707-2707"},{"$window":"A213:2708-2708"},{"$window":"A213:2762-2762"},{"$window":"A213:2763-2763"},{"$window":"A213:2811-2811"},{"$window":"A213:2812-2812"},{"$window":"A213:2914-2914"},{"$window":"A213:2915-2915"},{"$window":"A213:2947-2947"},{"$window":"A213:2948-2948"},{"$window":"A213:2964-2964"},{"$window":"A213:2965-2965"},{"$window":"A213:2974-2974"},{"$window":"A213:2975-2975"},{"$window":"A214:897-897"},{"$window":"A214:897-924"},{"$window":"A214:898-898"},{"$window":"A214:899-899"},{"$window":"A214:900-900"},{"$window":"A214:901-901"},{"$window":"A214:902-902"},{"$window":"A214:903-903"},{"$window":"A214:904-904"},{"$window":"A214:905-905"},{"$window":"A214:906-906"},{"$window":"A214:907-907"},{"$window":"A214:908-908"},{"$window":"A214:909-909"},{"$window":"A214:910-910"},{"$window":"A214:911-911"},{"$window":"A214:912-912"},{"$window":"A214:913-913"},{"$window":"A214:914-914"},{"$window":"A214:915-915"},{"$window":"A214:916-916"},{"$window":"A214:917-917"},{"$window":"A214:918-918"},{"$window":"A214:919-919"},{"$window":"A214:920-920"},{"$window":"A214:921-921"},{"$window":"A214:922-922"},{"$window":"A214:923-923"},{"$window":"A214:924-924"},{"$window":"A214:925-925"},{"$window":"A214:926-926"},{"$window":"A214:927-927"},{"$window":"A214:928-928"},{"$window":"A214:929-929"},{"$window":"A214:930-930"},{"$window":"A214:931-931"},{"$window":"A214:932-932"},{"$window":"A214:933-933"},{"$window":"A214:934-934"},{"$window":"A214:934-961"},{"$window":"A214:935-935"},{"$window":"A214:936-936"},{"$window":"A214:937-937"},{"$window":"A214:938-938"},{"$window":"A214:939-939"},{"$window":"A214:940-940"},{"$window":"A214:941-941"},{"$window":"A214:942-942"},{"$window":"A214:943-943"},{"$window":"A214:944-944"},{"$window":"A214:945-945"},{"$window":"A214:946-946"},{"$window":"A214:947-947"},{"$window":"A214:948-948"},{"$window":"A214:949-949"},{"$window":"A214:950-950"},{"$window":"A214:951-951"},{"$window":"A214:952-952"},{"$window":"A214:953-953"},{"$window":"A214:954-954"},{"$window":"A214:955-955"},{"$window":"A214:956-956"},{"$window":"A214:957-957"},{"$window":"A214:958-958"},{"$window":"A214:959-959"},{"$window":"A214:960-960"},{"$window":"A214:961-961"},{"$window":"A214:965-965"},{"$window":"A214:966-966"},{"$window":"A214:967-967"},{"$window":"A214:968-968"},{"$window":"A214:969-969"},{"$window":"A214:970-970"},{"$window":"A214:971-971"},{"$window":"A214:972-972"},{"$window":"A214:973-973"},{"$window":"A214:974-974"},{"$window":"A214:975-975"},{"$window":"A214:976-976"},{"$window":"A215:611-611"},{"$window":"A215:612-612"},{"$window":"A215:613-613"},{"$window":"A215:614-614"},{"$window":"A215:616-616"},{"$window":"A215:617-617"},{"$window":"A215:618-618"},{"$window":"A215:620-620"},{"$window":"A215:621-621"},{"$window":"A215:622-622"},{"$window":"A215:623-623"},{"$window":"A215:624-624"},{"$window":"A215:625-625"},{"$window":"A215:626-626"},{"$window":"A215:627-627"},{"$window":"A215:628-628"},{"$window":"A215:629-629"},{"$window":"A215:630-630"},{"$window":"A215:631-631"},{"$window":"A215:632-632"},{"$window":"A215:633-633"},{"$window":"A215:676-676"},{"$window":"A215:677-677"},{"$window":"A215:678-678"},{"$window":"A215:679-679"},{"$window":"A215:681-681"},{"$window":"A215:682-682"},{"$window":"A215:683-683"},{"$window":"A215:685-685"},{"$window":"A215:686-686"},{"$window":"A215:687-687"},{"$window":"A215:688-688"},{"$window":"A215:689-689"},{"$window":"A215:690-690"},{"$window":"A215:691-691"},{"$window":"A215:692-692"},{"$window":"A215:693-693"},{"$window":"A215:694-694"},{"$window":"A215:695-695"},{"$window":"A215:696-696"},{"$window":"A215:697-697"},{"$window":"A215:698-698"},{"$window":"A215:699-699"},{"$window":"A215:700-700"},{"$window":"A215:701-701"},{"$window":"A215:702-702"},{"$window":"A215:703-703"},{"$window":"A215:704-704"},{"$window":"A215:705-705"},{"$window":"A215:706-706"},{"$window":"A215:707-707"},{"$window":"A215:708-708"},{"$window":"A215:709-709"},{"$window":"A215:710-710"},{"$window":"A215:711-711"},{"$window":"A215:712-712"},{"$window":"A215:713-713"},{"$window":"A215:746-746"},{"$window":"A215:747-747"},{"$window":"A215:748-748"},{"$window":"A215:749-749"},{"$window":"A215:750-750"},{"$window":"A215:751-751"},{"$window":"A215:753-753"},{"$window":"A215:754-754"},{"$window":"A215:755-755"},{"$window":"A215:756-756"},{"$window":"A215:758-758"},{"$window":"A215:759-759"},{"$window":"A215:760-760"},{"$window":"A215:761-761"},{"$window":"A215:762-762"},{"$window":"A215:763-763"},{"$window":"A215:764-764"},{"$window":"A215:765-765"},{"$window":"A215:766-766"},{"$window":"A215:767-767"},{"$window":"A215:768-768"},{"$window":"A215:769-769"},{"$window":"A215:770-770"},{"$window":"A215:771-771"},{"$window":"A215:772-772"},{"$window":"A215:773-773"},{"$window":"A215:774-774"},{"$window":"A215:775-775"},{"$window":"A215:776-776"},{"$window":"A215:777-777"},{"$window":"A215:778-778"},{"$window":"A215:779-779"},{"$window":"A215:780-780"},{"$window":"A215:781-781"},{"$window":"A215:782-782"},{"$window":"A215:783-783"},{"$window":"A215:784-784"},{"$window":"A215:785-785"},{"$window":"A215:786-786"},{"$window":"A215:790-790"},{"$window":"A215:791-791"},{"$window":"A215:792-792"},{"$window":"A215:793-793"},{"$window":"A215:794-794"},{"$window":"A215:795-795"},{"$window":"A215:797-797"},{"$window":"A215:798-798"},{"$window":"A215:799-799"},{"$window":"A215:800-800"},{"$window":"A215:802-802"},{"$window":"A215:803-803"},{"$window":"A215:804-804"},{"$window":"A215:805-805"},{"$window":"A215:806-806"},{"$window":"A215:807-807"},{"$window":"A215:808-808"},{"$window":"A215:809-809"},{"$window":"A215:810-810"},{"$window":"A215:811-811"},{"$window":"A215:812-812"},{"$window":"A215:813-813"},{"$window":"A215:814-814"},{"$window":"A215:815-815"},{"$window":"A215:816-816"},{"$window":"A215:817-817"},{"$window":"A215:818-818"},{"$window":"A215:819-819"},{"$window":"A215:820-820"},{"$window":"A215:821-821"},{"$window":"A215:822-822"},{"$window":"A215:823-823"},{"$window":"A215:824-824"},{"$window":"A215:825-825"},{"$window":"A215:826-826"},{"$window":"A215:827-827"},{"$window":"A215:828-828"},{"$window":"A215:885-885"},{"$window":"A215:886-886"},{"$window":"A215:887-887"},{"$window":"A215:888-888"},{"$window":"A215:889-889"},{"$window":"A215:890-890"},{"$window":"A215:891-891"},{"$window":"A215:892-892"},{"$window":"A215:901-901"},{"$window":"A215:902-902"},{"$window":"A215:903-903"},{"$window":"A215:904-904"},{"$window":"A215:905-905"},{"$window":"A215:906-906"},{"$window":"A215:907-907"},{"$window":"A215:908-908"},{"$window":"A215:917-917"},{"$window":"A215:918-918"},{"$window":"A215:919-919"},{"$window":"A215:920-920"},{"$window":"A215:921-921"},{"$window":"A215:922-922"},{"$window":"A215:923-923"},{"$window":"A215:924-924"},{"$window":"A215:925-925"},{"$window":"A215:926-926"},{"$window":"A215:927-927"},{"$window":"A215:928-928"},{"$window":"A215:929-929"},{"$window":"A215:930-930"},{"$window":"A215:931-931"},{"$window":"A215:932-932"},{"$window":"A215:944-944"},{"$window":"A215:945-945"},{"$window":"A215:946-946"},{"$window":"A215:947-947"},{"$window":"A215:948-948"},{"$window":"A215:949-949"},{"$window":"A215:950-950"},{"$window":"A215:951-951"},{"$window":"A215:952-952"},{"$window":"A215:953-953"},{"$window":"A215:954-954"},{"$window":"A215:955-955"},{"$window":"A215:956-956"},{"$window":"A215:957-957"},{"$window":"A215:958-958"},{"$window":"A215:959-959"},{"$window":"A215:960-960"},{"$window":"A215:961-961"},{"$window":"A215:962-962"},{"$window":"A215:963-963"},{"$window":"A215:965-965"},{"$window":"A215:966-966"},{"$window":"A215:967-967"},{"$window":"A215:968-968"},{"$window":"A215:969-969"},{"$window":"A215:970-970"},{"$window":"A215:971-971"},{"$window":"A215:977-977"},{"$window":"A215:978-978"},{"$window":"A215:979-979"},{"$window":"A215:980-980"},{"$window":"A215:981-981"},{"$window":"A215:982-982"},{"$window":"A215:983-983"},{"$window":"A215:984-984"},{"$window":"A215:985-985"},{"$window":"A215:986-986"},{"$window":"A215:987-987"},{"$window":"A215:988-988"},{"$window":"A215:989-989"},{"$window":"A215:990-990"},{"$window":"A215:991-991"},{"$window":"A215:993-993"},{"$window":"A215:994-994"},{"$window":"B213:1617-1617"},{"$window":"B213:2403-2403"},{"$window":"B213:2465-2465"},{"$window":"B213:2508-2508"},{"$window":"B213:2551-2551"},{"$window":"B213:2604-2604"},{"$window":"B213:2635-2635"},{"$window":"B213:2666-2666"},{"$window":"B213:2697-2697"},{"$window":"B213:2750-2750"},{"$window":"B213:2797-2797"},{"$window":"B213:2898-2898"},{"$window":"B213:2929-2929"},{"$window":"B213:2944-2944"},{"$window":"B213:2952-2952"},{"$window":"B214:863-863"},{"$window":"B214:863-890"},{"$window":"B214:864-864"},{"$window":"B214:865-865"},{"$window":"B214:866-866"},{"$window":"B214:867-867"},{"$window":"B214:868-868"},{"$window":"B214:869-869"},{"$window":"B214:870-870"},{"$window":"B214:871-871"},{"$window":"B214:872-872"},{"$window":"B214:873-873"},{"$window":"B214:874-874"},{"$window":"B214:875-875"},{"$window":"B214:876-876"},{"$window":"B214:877-877"},{"$window":"B214:878-878"},{"$window":"B214:879-879"},{"$window":"B214:880-880"},{"$window":"B214:881-881"},{"$window":"B214:882-882"},{"$window":"B214:883-883"},{"$window":"B214:884-884"},{"$window":"B214:885-885"},{"$window":"B214:886-886"},{"$window":"B214:887-887"},{"$window":"B214:888-888"},{"$window":"B214:889-889"},{"$window":"B214:890-890"},{"$window":"B214:891-891"},{"$window":"B214:892-892"},{"$window":"B214:893-893"},{"$window":"B214:894-894"},{"$window":"B214:895-895"},{"$window":"B214:896-896"},{"$window":"B214:897-897"},{"$window":"B214:898-898"},{"$window":"B214:899-899"},{"$window":"B214:900-900"},{"$window":"B214:900-927"},{"$window":"B214:901-901"},{"$window":"B214:902-902"},{"$window":"B214:903-903"},{"$window":"B214:904-904"},{"$window":"B214:905-905"},{"$window":"B214:906-906"},{"$window":"B214:907-907"},{"$window":"B214:908-908"},{"$window":"B214:909-909"},{"$window":"B214:910-910"},{"$window":"B214:911-911"},{"$window":"B214:912-912"},{"$window":"B214:913-913"},{"$window":"B214:914-914"},{"$window":"B214:915-915"},{"$window":"B214:916-916"},{"$window":"B214:917-917"},{"$window":"B214:918-918"},{"$window":"B214:919-919"},{"$window":"B214:920-920"},{"$window":"B214:921-921"},{"$window":"B214:922-922"},{"$window":"B214:923-923"},{"$window":"B214:924-924"},{"$window":"B214:925-925"},{"$window":"B214:926-926"},{"$window":"B214:927-927"},{"$window":"B214:929-929"},{"$window":"B214:930-930"},{"$window":"B214:931-931"},{"$window":"B214:932-932"},{"$window":"B214:933-933"},{"$window":"B214:934-934"},{"$window":"B214:935-935"},{"$window":"B214:936-936"},{"$window":"B214:937-937"},{"$window":"B214:938-938"},{"$window":"B214:939-939"},{"$window":"B214:940-940"},{"$window":"B215:597-597"},{"$window":"B215:598-598"},{"$window":"B215:599-599"},{"$window":"B215:600-600"},{"$window":"B215:601-601"},{"$window":"B215:602-602"},{"$window":"B215:603-603"},{"$window":"B215:604-604"},{"$window":"B215:605-605"},{"$window":"B215:606-606"},{"$window":"B215:607-607"},{"$window":"B215:608-608"},{"$window":"B215:609-609"},{"$window":"B215:610-610"},{"$window":"B215:611-611"},{"$window":"B215:612-612"},{"$window":"B215:613-613"},{"$window":"B215:614-614"},{"$window":"B215:615-615"},{"$window":"B215:616-616"},{"$window":"B215:617-617"},{"$window":"B215:654-654"},{"$window":"B215:655-655"},{"$window":"B215:656-656"},{"$window":"B215:657-657"},{"$window":"B215:658-658"},{"$window":"B215:659-659"},{"$window":"B215:660-660"},{"$window":"B215:661-661"},{"$window":"B215:662-662"},{"$window":"B215:663-663"},{"$window":"B215:664-664"},{"$window":"B215:665-665"},{"$window":"B215:666-666"},{"$window":"B215:667-667"},{"$window":"B215:668-668"},{"$window":"B215:669-669"},{"$window":"B215:670-670"},{"$window":"B215:671-671"},{"$window":"B215:672-672"},{"$window":"B215:673-673"},{"$window":"B215:674-674"},{"$window":"B215:675-675"},{"$window":"B215:676-676"},{"$window":"B215:677-677"},{"$window":"B215:678-678"},{"$window":"B215:679-679"},{"$window":"B215:680-680"},{"$window":"B215:681-681"},{"$window":"B215:682-682"},{"$window":"B215:683-683"},{"$window":"B215:684-684"},{"$window":"B215:685-685"},{"$window":"B215:686-686"},{"$window":"B215:687-687"},{"$window":"B215:688-688"},{"$window":"B215:689-689"},{"$window":"B215:716-716"},{"$window":"B215:717-717"},{"$window":"B215:718-718"},{"$window":"B215:719-719"},{"$window":"B215:720-720"},{"$window":"B215:721-721"},{"$window":"B215:722-722"},{"$window":"B215:723-723"},{"$window":"B215:724-724"},{"$window":"B215:725-725"},{"$window":"B215:726-726"},{"$window":"B215:727-727"},{"$window":"B215:728-728"},{"$window":"B215:729-729"},{"$window":"B215:730-730"},{"$window":"B215:731-731"},{"$window":"B215:732-732"},{"$window":"B215:733-733"},{"$window":"B215:734-734"},{"$window":"B215:735-735"},{"$window":"B215:736-736"},{"$window":"B215:737-737"},{"$window":"B215:738-738"},{"$window":"B215:739-739"},{"$window":"B215:740-740"},{"$window":"B215:741-741"},{"$window":"B215:742-742"},{"$window":"B215:743-743"},{"$window":"B215:744-744"},{"$window":"B215:745-745"},{"$window":"B215:746-746"},{"$window":"B215:747-747"},{"$window":"B215:748-748"},{"$window":"B215:749-749"},{"$window":"B215:750-750"},{"$window":"B215:751-751"},{"$window":"B215:752-752"},{"$window":"B215:753-753"},{"$window":"B215:754-754"},{"$window":"B215:756-756"},{"$window":"B215:757-757"},{"$window":"B215:758-758"},{"$window":"B215:759-759"},{"$window":"B215:760-760"},{"$window":"B215:761-761"},{"$window":"B215:762-762"},{"$window":"B215:763-763"},{"$window":"B215:764-764"},{"$window":"B215:765-765"},{"$window":"B215:766-766"},{"$window":"B215:767-767"},{"$window":"B215:768-768"},{"$window":"B215:769-769"},{"$window":"B215:770-770"},{"$window":"B215:771-771"},{"$window":"B215:772-772"},{"$window":"B215:773-773"},{"$window":"B215:774-774"},{"$window":"B215:775-775"},{"$window":"B215:776-776"},{"$window":"B215:777-777"},{"$window":"B215:778-778"},{"$window":"B215:779-779"},{"$window":"B215:780-780"},{"$window":"B215:781-781"},{"$window":"B215:782-782"},{"$window":"B215:783-783"},{"$window":"B215:784-784"},{"$window":"B215:785-785"},{"$window":"B215:786-786"},{"$window":"B215:787-787"},{"$window":"B215:788-788"},{"$window":"B215:789-789"},{"$window":"B215:790-790"},{"$window":"B215:791-791"},{"$window":"B215:792-792"},{"$window":"B215:836-836"},{"$window":"B215:838-838"},{"$window":"B215:840-840"},{"$window":"B215:842-842"},{"$window":"B215:843-843"},{"$window":"B215:846-846"},{"$window":"B215:848-848"},{"$window":"B215:850-850"},{"$window":"B215:852-852"},{"$window":"B215:853-853"},{"$window":"B215:856-856"},{"$window":"B215:858-858"},{"$window":"B215:860-860"},{"$window":"B215:862-862"},{"$window":"B215:863-863"},{"$window":"B215:866-866"},{"$window":"B215:868-868"},{"$window":"B215:870-870"},{"$window":"B215:872-872"},{"$window":"B215:873-873"},{"$window":"B215:876-876"},{"$window":"B215:878-878"},{"$window":"B215:880-880"},{"$window":"B215:882-882"},{"$window":"B215:883-883"},{"$window":"B215:886-886"},{"$window":"B215:888-888"},{"$window":"B215:890-890"},{"$window":"B215:892-892"},{"$window":"B215:893-893"},{"$window":"B215:896-896"},{"$window":"B215:898-898"},{"$window":"B215:900-900"},{"$window":"B215:902-902"},{"$window":"B215:903-903"},{"$window":"B215:906-906"},{"$window":"B215:908-908"},{"$window":"B215:910-910"},{"$window":"B215:912-912"},{"$window":"B215:913-913"},{"$window":"B215:916-916"},{"$window":"B215:917-917"},{"$window":"B215:918-918"},{"$window":"B215:919-919"},{"$window":"B215:920-920"},{"$window":"B215:921-921"},{"$window":"B215:922-922"},{"$window":"B215:923-923"},{"$window":"B215:924-924"},{"$window":"B215:925-925"},{"$window":"B215:926-926"},{"$window":"B215:927-927"},{"$window":"B215:928-928"},{"$window":"B215:929-929"},{"$window":"B215:930-930"},{"$window":"B215:931-931"},{"$window":"B215:932-932"},{"$window":"B215:933-933"},{"$window":"B215:934-934"},{"$window":"B215:935-935"},{"$window":"B215:936-936"},{"$window":"B215:937-937"},{"$window":"B215:938-938"},{"$window":"B215:939-939"},{"$window":"B215:940-940"},{"$window":"B215:941-941"},{"$window":"B215:942-942"},{"$window":"B215:946-946"},{"$window":"B215:947-947"},{"$window":"B215:948-948"},{"$window":"B215:949-949"},{"$window":"B215:950-950"},{"$window":"B215:951-951"},{"$window":"B215:952-952"},{"$window":"B215:953-953"},{"$window":"B215:954-954"},{"$window":"B215:955-955"},{"$window":"B215:956-956"},{"$window":"B215:957-957"},{"$window":"B215:958-958"},{"$window":"B215:959-959"},{"$window":"B215:960-960"},{"$window":"B215:961-961"},{"$window":"B215:962-962"},{"$window":"D215:4845-4845"},{"$window":"D215:4846-4846"},{"$window":"D215:4847-4847"},{"$window":"D215:4848-4848"},{"$window":"D215:4849-4849"},{"$window":"D215:4850-4850"},{"$window":"D215:4851-4851"},{"$window":"D215:4852-4852"},{"$window":"D215:4853-4853"},{"$window":"D215:4854-4854"},{"$window":"D215:4855-4855"},{"$window":"D215:4856-4856"},{"$window":"D215:4857-4857"},{"$window":"D215:4858-4858"},{"$window":"D215:4859-4859"},{"$window":"D215:4860-4860"},{"$window":"D215:4861-4861"},{"$window":"D215:4862-4862"},{"$window":"D215:4863-4863"},{"$window":"D215:4864-4864"},{"$window":"D215:4865-4865"},{"$window":"D215:4866-4866"},{"$window":"D215:4867-4867"},{"$window":"D215:4868-4868"},{"$window":"D215:4869-4869"},{"$window":"D215:4870-4870"},{"$window":"D215:4871-4871"},{"$window":"D215:4872-4872"},{"$window":"D215:4873-4873"},{"$window":"D215:4874-4874"},{"$window":"D215:4875-4875"},{"$window":"D215:4876-4876"},{"$window":"D215:4877-4877"},{"$window":"D215:4878-4878"},{"$window":"D215:4879-4879"},{"$window":"D215:4880-4880"},{"$window":"D215:4881-4881"},{"$window":"D215:4883-4883"},{"$window":"D215:4884-4884"},{"$window":"D215:4885-4885"},{"$window":"D215:4886-4886"},{"$window":"D215:4887-4887"},{"$window":"D215:4888-4888"},{"$window":"D215:4889-4889"},{"$window":"D215:4890-4890"},{"$window":"D215:4891-4891"},{"$window":"D215:4892-4892"},{"$window":"D215:4893-4893"},{"$window":"D215:4894-4894"},{"$window":"D215:4895-4895"},{"$window":"D215:4896-4896"},{"$window":"D215:4897-4897"},{"$window":"D215:4917-4917"},{"$window":"D215:4919-4919"},{"$window":"D215:4920-4920"},{"$window":"D215:4921-4921"},{"$window":"D215:4922-4922"},{"$window":"D215:4923-4923"},{"$window":"D215:4924-4924"},{"$window":"D215:4925-4925"},{"$window":"D215:4926-4926"},{"$window":"D215:4927-4927"},{"$window":"D215:4928-4928"},{"$window":"D215:4929-4929"},{"$window":"D215:4930-4930"},{"$window":"E215:4106-4106"},{"$window":"E215:4107-4107"},{"$window":"E215:4108-4108"},{"$window":"E215:4109-4109"},{"$window":"E215:4110-4110"},{"$window":"E215:4111-4111"},{"$window":"E215:4112-4112"},{"$window":"E215:4113-4113"},{"$window":"E215:4114-4114"},{"$window":"E215:4115-4115"},{"$window":"E215:4116-4116"},{"$window":"E215:4117-4117"},{"$window":"E215:4118-4118"},{"$window":"E215:4119-4119"},{"$window":"E215:4120-4120"},{"$window":"E215:4121-4121"},{"$window":"E215:4122-4122"},{"$window":"E215:4123-4123"},{"$window":"E215:4124-4124"},{"$window":"E215:4125-4125"},{"$window":"E215:4126-4126"},{"$window":"E215:4127-4127"},{"$window":"E215:4128-4128"},{"$window":"E215:4129-4129"},{"$window":"E215:4130-4130"},{"$window":"E215:4131-4131"},{"$window":"E215:4132-4132"},{"$window":"E215:4133-4133"},{"$window":"E215:4134-4134"},{"$window":"E215:4135-4135"},{"$window":"E215:4136-4136"},{"$window":"E215:4137-4137"},{"$window":"E215:4138-4138"},{"$window":"E215:4139-4139"},{"$window":"E215:4140-4140"},{"$window":"E215:4141-4141"},{"$window":"E215:4142-4142"},{"$window":"E215:4150-4150"},{"$window":"E215:4151-4151"},{"$window":"E215:4152-4152"},{"$window":"E215:4153-4153"},{"$window":"E215:4154-4154"},{"$window":"E215:4155-4155"},{"$window":"E215:4156-4156"},{"$window":"E215:4157-4157"},{"$window":"E215:4158-4158"},{"$window":"E215:4159-4159"},{"$window":"E215:4160-4160"},{"$window":"E215:4161-4161"},{"$window":"E215:4162-4162"},{"$window":"E215:4163-4163"},{"$window":"E215:4164-4164"},{"$window":"HL:119-121"},{"$window":"HL:265-267"},{"$window":"HL:277-284"},{"$window":"I215:142-142"},{"$window":"I215:143-143"},{"$window":"I215:144-144"},{"$window":"I215:145-145"},{"$window":"I215:146-146"},{"$window":"I215:147-147"},{"$window":"I215:148-148"},{"$window":"I215:149-149"},{"$window":"I215:150-150"},{"$window":"I215:151-151"},{"$window":"I215:152-152"},{"$window":"I215:153-153"},{"$window":"I215:154-154"},{"$window":"I215:155-155"},{"$window":"I215:156-156"},{"$window":"I215:157-157"},{"$window":"I215:158-158"},{"$window":"I215:159-159"},{"$window":"I215:160-160"},{"$window":"I215:161-161"},{"$window":"I215:162-162"},{"$window":"I215:163-163"},{"$window":"I215:164-164"},{"$window":"I215:165-165"},{"$window":"I215:166-166"},{"$window":"I215:167-167"},{"$window":"I215:168-168"},{"$window":"I215:169-169"},{"$window":"I215:170-170"},{"$window":"I215:171-171"},{"$window":"I215:172-172"},{"$window":"I215:173-173"},{"$window":"I215:174-174"},{"$window":"I215:175-175"},{"$window":"I215:176-176"},{"$window":"I215:177-177"},{"$window":"I215:178-178"},{"$window":"M213:136-136"},{"$window":"M213:207-207"},{"$window":"T213:412-412"},{"$window":"T213:419-419"},{"$window":"T213:420-420"},{"$window":"T213:421-421"},{"$window":"T213:422-422"},{"$window":"T213:423-423"},{"$window":"T213:425-425"},{"$window":"T213:427-427"},{"$window":"T213:428-428"},{"$window":"T213:429-429"},{"$window":"T213:430-430"},{"$window":"T213:431-431"},{"$window":"T213:432-432"},{"$window":"T213:433-433"},{"$window":"T213:434-434"},{"$window":"T213:436-436"},{"$window":"T213:437-437"},{"$window":"T213:439-439"},{"$window":"T213:482-482"},{"$window":"T213:495-495"},{"$window":"T213:496-496"},{"$window":"T213:497-497"},{"$window":"T213:498-498"},{"$window":"T213:499-499"},{"$window":"T213:502-502"},{"$window":"T213:508-508"},{"$window":"T213:509-509"},{"$window":"T213:510-510"},{"$window":"T213:511-511"},{"$window":"T213:512-512"},{"$window":"T213:513-513"},{"$window":"T213:514-514"},{"$window":"T213:515-515"},{"$window":"T213:518-518"},{"$window":"T213:519-519"},{"$window":"T213:523-523"},{"$window":"T214:1088-1088"},{"$window":"T214:1089-1089"},{"$window":"T214:1090-1090"},{"$window":"T214:1091-1091"},{"$window":"T214:1092-1092"},{"$window":"T214:1093-1093"},{"$window":"T214:1094-1094"},{"$window":"T214:1095-1095"},{"$window":"T214:1096-1096"},{"$window":"T214:1097-1097"},{"$window":"T214:1098-1098"},{"$window":"T214:1099-1099"},{"$window":"T214:1100-1100"},{"$window":"T214:1101-1101"},{"$window":"T214:1102-1102"},{"$window":"T214:1165-1165"},{"$window":"T214:1166-1166"},{"$window":"T214:1167-1167"},{"$window":"T214:1168-1168"},{"$window":"T214:1169-1169"},{"$window":"T214:1170-1170"},{"$window":"T214:1171-1171"},{"$window":"T214:1172-1172"},{"$window":"T214:1173-1173"},{"$window":"T214:1174-1174"},{"$window":"T214:1175-1175"},{"$window":"T214:1176-1176"},{"$window":"T214:1177-1177"},{"$window":"T214:1178-1178"},{"$window":"T214:1179-1179"}],{"$window":"C285:859-977"},{"$window":"I214:143-147"},{"$window":"I214:171-179"},{"$window":"I215:138-139"},{"$window":"I215:183-213"},{"$window":"AD215:85-89"},{"$window":"AD215:232-232"},{"$window":"K215:116-117"}]}
source_versions: {"A213":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml","version":"ec37b2660cd3","git_blob_short12":"f7b45f750652","bytes":429576,"LF":3072,"sha256_short12":"8af01894f93a"},"A214":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml","version":"ab5082b86f47","git_blob_short12":"e44205faed70","bytes":311366,"LF":1069,"sha256_short12":"51a2ffb89218"},"A215":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml","version":"db74f81d30f9","git_blob_short12":"e4e68921edce","bytes":198386,"LF":997,"sha256_short12":"ebb26c94906d"},"A216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml","version":"216 作者本机冻结","git_blob_short12":"24deece3c901","bytes":244657,"LF":1359,"sha256_short12":"6deeb30b5ca9"},"AD215":{"path":"agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md","version":"10d0cab62e60","git_blob_short12":"270de851754f","bytes":53787,"LF":493,"sha256_short12":"6157cb915525"},"B213":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot","version":"ec37b2660cd3","git_blob_short12":"34d7273b3e78","bytes":441944,"LF":3055,"sha256_short12":"71a1f230624a"},"B214":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot","version":"ab5082b86f47","git_blob_short12":"ccba3b5f39ae","bytes":322044,"LF":1036,"sha256_short12":"12eb2d156e8f"},"B215":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot","version":"db74f81d30f9","git_blob_short12":"4df985434574","bytes":205773,"LF":966,"sha256_short12":"563ce91fd1d7"},"B216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot","version":"216 作者本机冻结","git_blob_short12":"9ac10766d951","bytes":264143,"LF":1285,"sha256_short12":"b5cca1a6ac82"},"BDP":{"path":"mykernel/include/linux/block/blkdev.h","version":"a039d9803ade","git_blob_short12":"2bf5d205c993","bytes":42329,"LF":1314,"sha256_short12":"91f5d842c6f9"},"BINF":{"path":"mykernel/sched/forkexec/exec.c","version":"a039d9803ade","git_blob_short12":"0861ebae6fc2","bytes":35950,"LF":1463,"sha256_short12":"b48313eb8a34"},"C184":{"path":"agent-workspace/lead/MYOS2-LEAD-002/184-user-yield-task-selection-contract.md","version":"37b5348b63c1","git_blob_short12":"cb9cca74a442","bytes":17067,"LF":88,"sha256_short12":"f056c04d3b6a"},"C215OLD":{"path":"agent-workspace/lead/MYOS2-LEAD-002/215-user-brk-range-accounting-contract.md","version":"37b5348b63c1","git_blob_short12":"6fa412b3da3e","bytes":30333,"LF":254,"sha256_short12":"992ecfec8d4e"},"C279":{"path":"agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md","version":"37b5348b63c1","git_blob_short12":"287cb6d09dd9","bytes":71199,"LF":614,"sha256_short12":"1e7fba543abe"},"C285":{"path":"agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md","version":"37b5348b63c1","git_blob_short12":"88b176c2957b","bytes":70049,"LF":1040,"sha256_short12":"cdad2bb81e0c"},"C286":{"path":"agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md","version":"10d0cab62e60","git_blob_short12":"037ada80eae5","bytes":79063,"LF":927,"sha256_short12":"630dbcf04ae1"},"C80":{"path":"agent-workspace/lead/MYOS2-LEAD-002/80-user-wait-wake-consistency-contract.md","version":"37b5348b63c1","git_blob_short12":"a1d9d2bffdd6","bytes":10712,"LF":103,"sha256_short12":"ac25e439fc8e"},"CONST":{"path":"mykernel/lib/list/double_list_const.h","version":"a039d9803ade","git_blob_short12":"32656c6d8cda","bytes":233,"LF":7,"sha256_short12":"46d0a8f82c43"},"CT":{"path":"mykernel/include/linux/compiler/compiler_types.h","version":"a039d9803ade","git_blob_short12":"77c23bdeda76","bytes":14108,"LF":427,"sha256_short12":"23be454660b2"},"D215":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","version":"db74f81d30f9","git_blob_short12":"a7db623e07f0","bytes":1721828,"LF":4930,"sha256_short12":"57a495c5ff25"},"D216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","version":"216 作者本机冻结","git_blob_short12":"cbb2c3667c7d","bytes":2152991,"LF":3771,"sha256_short12":"72272935a77f"},"DEBUG":{"path":"mykernel/include/linux/compiler/myos_debug_option.h","version":"a039d9803ade","git_blob_short12":"bae21b81b371","bytes":359,"LF":18,"sha256_short12":"e2ec4a998830"},"DL":{"path":"mykernel/lib/list/double_list.h","version":"a039d9803ade","git_blob_short12":"6e3e1aa8e724","bytes":19400,"LF":694,"sha256_short12":"b6922e81da76"},"DLC":{"path":"mykernel/lib/list/double_list.c","version":"a039d9803ade","git_blob_short12":"3b9ab682a5e3","bytes":48,"LF":1,"sha256_short12":"555e8cba7a55"},"DM":{"path":"mykernel/lib/list/double_list_macro.h","version":"a039d9803ade","git_blob_short12":"985a8262e578","bytes":13145,"LF":352,"sha256_short12":"388692fb26f5"},"DT":{"path":"mykernel/lib/list/double_list_types.h","version":"a039d9803ade","git_blob_short12":"2ef93df3fe63","bytes":309,"LF":17,"sha256_short12":"d457017a2713"},"E215":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md","version":"db74f81d30f9","git_blob_short12":"ae77a65ab32c","bytes":1188993,"LF":4772,"sha256_short12":"4c47b32963b6"},"E216":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md","version":"216 作者本机冻结","git_blob_short12":"e8f51db56b81","bytes":1404180,"LF":3269,"sha256_short12":"46f8924dfb15"},"ERR":{"path":"mykernel/include/linux/kernel/err.h","version":"a039d9803ade","git_blob_short12":"7cef4a3857f9","bytes":1620,"LF":71,"sha256_short12":"857d62af480e"},"FS216":{"path":"mykernel/include/linux/fs/fs.h","version":"a039d9803ade","git_blob_short12":"fe527991618b","bytes":121597,"LF":3508,"sha256_short12":"a05313d1cfc5"},"GH":{"path":"mykernel/block/genhd.c","version":"a039d9803ade","git_blob_short12":"605a982b099a","bytes":4742,"LF":203,"sha256_short12":"4ef990e4073b"},"GHd":{"path":"mykernel/include/linux/block/genhd.h","version":"a039d9803ade","git_blob_short12":"6d9b3ba5295b","bytes":8712,"LF":291,"sha256_short12":"4e3a69a47149"},"HL":{"path":"mykernel/lib/list/hash_list.h","version":"a039d9803ade","git_blob_short12":"91330c9d43a6","bytes":6895,"LF":287,"sha256_short12":"3941aeba1e7b"},"HT":{"path":"mykernel/lib/list/hash_list_types.h","version":"a039d9803ade","git_blob_short12":"d3fab0640554","bytes":295,"LF":16,"sha256_short12":"ebf03cddd902"},"I214":{"path":"snapshots/window-211-215/round-214/reviewer-notes/original.md","version":"本机具名留存","git_blob_short12":"9e2f771842d1","bytes":46221,"LF":339,"sha256_short12":"d3e6b8bd40ba"},"I215":{"path":"snapshots/window-211-215/round-215/reviewer-notes/original.md","version":"本机具名留存","git_blob_short12":"fded31217f65","bytes":49396,"LF":399,"sha256_short12":"f32bd6017059"},"K215":{"path":"agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md","version":"10d0cab62e60","git_blob_short12":"a7ee67c50520","bytes":12111,"LF":191,"sha256_short12":"ed97a5967aef"},"KDEV":{"path":"mykernel/include/linux/kernel/kdev_t.h","version":"a039d9803ade","git_blob_short12":"bf05dd06471e","bytes":2075,"LF":82,"sha256_short12":"36d955513261"},"KT":{"path":"mykernel/sched/forkexec/kthread.c","version":"a039d9803ade","git_blob_short12":"4782afc6b3f2","bytes":9390,"LF":362,"sha256_short12":"8e55535a9a0f"},"M213":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md","version":"ec37b2660cd3","git_blob_short12":"7afe3afc38c6","bytes":32517,"LF":289,"sha256_short12":"39da041bb154"},"RO":{"path":"mykernel/include/linux/kernel/asm-generic/rwonce.h","version":"a039d9803ade","git_blob_short12":"43007188d892","bytes":3099,"LF":91,"sha256_short12":"91796959785e"},"RT":{"path":"mykernel/sched/scheduler/myos_rt.c","version":"a039d9803ade","git_blob_short12":"593cc9f11b96","bytes":1844,"LF":67,"sha256_short12":"71fcb4b48a41"},"T213":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md","version":"ec37b2660cd3","git_blob_short12":"679f977359fc","bytes":77976,"LF":578,"sha256_short12":"27fb92938f75"},"T214":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md","version":"ab5082b86f47","git_blob_short12":"eec9ac6ede49","bytes":156503,"LF":1198,"sha256_short12":"4943f0f340e9"},"T215":{"path":"agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md","version":"db74f81d30f9","git_blob_short12":"d4b45de10e8d","bytes":28977,"LF":363,"sha256_short12":"626905dab866"},"TD":{"path":"mykernel/lib/lib_type_declaration.h","version":"a039d9803ade","git_blob_short12":"6b606cc3a7d2","bytes":532,"LF":24,"sha256_short12":"16e6f0a09860"},"TYP":{"path":"mykernel/include/linux/kernel/types.h","version":"a039d9803ade","git_blob_short12":"ef531baa8317","bytes":6524,"LF":240,"sha256_short12":"455ddf978d1c"}}
source_ranges:
  DT:8-16: {"source":"DT","lines":[8,16],"bytes":116,"LF":9,"sha256_short12":"b2fbe231f21b"}
  TD:8-11: {"source":"TD","lines":[8,11],"bytes":114,"LF":4,"sha256_short12":"e18fa545286a"}
  TYP:46-46: {"source":"TYP","lines":[46,46],"bytes":25,"LF":1,"sha256_short12":"476d2340cfe1"}
  TYP:105-105: {"source":"TYP","lines":[105,105],"bytes":32,"LF":1,"sha256_short12":"b5c8f805b86d"}
  DL:22-27: {"source":"DL","lines":[22,27],"bytes":112,"LF":6,"sha256_short12":"c2fc625b0486"}
  DL:125-138: {"source":"DL","lines":[125,138],"bytes":432,"LF":14,"sha256_short12":"26c00dd47e30"}
  DL:693-695: {"source":"DL","lines":[693,695],"bytes":43,"LF":2,"sha256_short12":"b939feead115"}
  DLC:1-2: {"source":"DLC","lines":[1,2],"bytes":48,"LF":1,"sha256_short12":"555e8cba7a55"}
  DEBUG:6-16: {"source":"DEBUG","lines":[6,16],"bytes":235,"LF":11,"sha256_short12":"517fd4c67f91"}
  RO:54-63: {"source":"RO","lines":[54,63],"bytes":265,"LF":10,"sha256_short12":"ecef50d6a358"}
  CONST:5-6: {"source":"CONST","lines":[5,6],"bytes":80,"LF":2,"sha256_short12":"bfc8f8f68ba3"}
  DL:147-152: {"source":"DL","lines":[147,152],"bytes":130,"LF":6,"sha256_short12":"6e7b48b2264e"}
  DL:160-179: {"source":"DL","lines":[160,179],"bytes":555,"LF":20,"sha256_short12":"51bf4525615c"}
  DL:187-197: {"source":"DL","lines":[187,197],"bytes":249,"LF":11,"sha256_short12":"ea62bcc46092"}
  DL:219-223: {"source":"DL","lines":[219,223],"bytes":128,"LF":5,"sha256_short12":"675207dbdc2d"}
  DL:233-238: {"source":"DL","lines":[233,238],"bytes":134,"LF":6,"sha256_short12":"e5f7da7c251c"}
  DL:253-260: {"source":"DL","lines":[253,260],"bytes":163,"LF":8,"sha256_short12":"bdb8295379bc"}
  DL:278-283: {"source":"DL","lines":[278,283],"bytes":121,"LF":6,"sha256_short12":"ee71ed4bf95e"}
  DL:366-371: {"source":"DL","lines":[366,371],"bytes":141,"LF":6,"sha256_short12":"e2fddf3e8620"}
  DL:378-392: {"source":"DL","lines":[378,392],"bytes":412,"LF":15,"sha256_short12":"4fe0c41791b0"}
  DM:88-91: {"source":"DM","lines":[88,91],"bytes":127,"LF":4,"sha256_short12":"ed44337b2a3f"}
  DM:340-341: {"source":"DM","lines":[340,341],"bytes":84,"LF":2,"sha256_short12":"ed877aaa1c5e"}
  DL:419-423: {"source":"DL","lines":[419,423],"bytes":122,"LF":5,"sha256_short12":"582de72635f2"}
  DL:633-642: {"source":"DL","lines":[633,642],"bytes":213,"LF":10,"sha256_short12":"f55b9a6a2c8d"}
  DL:650-660: {"source":"DL","lines":[650,660],"bytes":246,"LF":11,"sha256_short12":"3e231c3018ef"}
  DL:668-679: {"source":"DL","lines":[668,679],"bytes":247,"LF":12,"sha256_short12":"0bc81c89ddec"}
  DL:681-690: {"source":"DL","lines":[681,690],"bytes":221,"LF":10,"sha256_short12":"8039b029e4fb"}
  C286:745-789: {"source":"C286","lines":[745,789],"bytes":13182,"LF":45,"sha256_short12":"59490e931435"}
  A216:109-125: {"source":"A216","lines":[109,125],"bytes":2238,"LF":17,"sha256_short12":"c3c557d46269"}
  A216:136-148: {"source":"A216","lines":[136,148],"bytes":2409,"LF":13,"sha256_short12":"f6642aa7be8d"}
  A216:149-195: {"source":"A216","lines":[149,195],"bytes":6654,"LF":47,"sha256_short12":"06c8fcb2fcc2"}
  A216:206-218: {"source":"A216","lines":[206,218],"bytes":3110,"LF":13,"sha256_short12":"c21b59ae8266"}
  A216:219-272: {"source":"A216","lines":[219,272],"bytes":8202,"LF":54,"sha256_short12":"054290b286e1"}
  A216:283-295: {"source":"A216","lines":[283,295],"bytes":3110,"LF":13,"sha256_short12":"3e355b7abffe"}
  A216:296-377: {"source":"A216","lines":[296,377],"bytes":11762,"LF":82,"sha256_short12":"b1e4250eea98"}
  A216:388-400: {"source":"A216","lines":[388,400],"bytes":3107,"LF":13,"sha256_short12":"cbc7a8c54eb5"}
  A216:401-459: {"source":"A216","lines":[401,459],"bytes":8365,"LF":59,"sha256_short12":"5405bd48a25a"}
  A216:470-482: {"source":"A216","lines":[470,482],"bytes":3110,"LF":13,"sha256_short12":"918cef0ead2f"}
  A216:483-564: {"source":"A216","lines":[483,564],"bytes":11762,"LF":82,"sha256_short12":"f17149af5b09"}
  A216:575-587: {"source":"A216","lines":[575,587],"bytes":3110,"LF":13,"sha256_short12":"d24624a56efd"}
  A216:588-646: {"source":"A216","lines":[588,646],"bytes":8365,"LF":59,"sha256_short12":"516eb1a5b7a6"}
  A216:657-669: {"source":"A216","lines":[657,669],"bytes":3109,"LF":13,"sha256_short12":"8976bdeb7f2f"}
  A216:670-716: {"source":"A216","lines":[670,716],"bytes":7312,"LF":47,"sha256_short12":"ae8172b9de8e"}
  A216:727-739: {"source":"A216","lines":[727,739],"bytes":2940,"LF":13,"sha256_short12":"7d57eadda690"}
  A216:740-779: {"source":"A216","lines":[740,779],"bytes":6150,"LF":40,"sha256_short12":"759e98c98915"}
  A216:780-819: {"source":"A216","lines":[780,819],"bytes":6074,"LF":40,"sha256_short12":"9284b0ee1d16"}
  A216:820-857: {"source":"A216","lines":[820,857],"bytes":5332,"LF":38,"sha256_short12":"5a1f43ce7d9c"}
  A216:858-897: {"source":"A216","lines":[858,897],"bytes":5998,"LF":40,"sha256_short12":"160bebe730a5"}
  A216:898-937: {"source":"A216","lines":[898,937],"bytes":5922,"LF":40,"sha256_short12":"0aea58929c95"}
  A216:938-977: {"source":"A216","lines":[938,977],"bytes":5848,"LF":40,"sha256_short12":"0b4d7a96a9cc"}
  A216:978-986: {"source":"A216","lines":[978,986],"bytes":1435,"LF":9,"sha256_short12":"c5472db38e09"}
  A216:987-994: {"source":"A216","lines":[987,994],"bytes":1429,"LF":8,"sha256_short12":"3c5d387bcf39"}
  A216:999-1011: {"source":"A216","lines":[999,1011],"bytes":3138,"LF":13,"sha256_short12":"f29b92f79d60"}
  A216:1013-1062: {"source":"A216","lines":[1013,1062],"bytes":7928,"LF":50,"sha256_short12":"4642f955edd4"}
  A216:1063-1112: {"source":"A216","lines":[1063,1112],"bytes":7928,"LF":50,"sha256_short12":"f3a1be4a2d81"}
  A216:1113-1162: {"source":"A216","lines":[1113,1162],"bytes":7924,"LF":50,"sha256_short12":"048e144cf51c"}
  A216:1165-1177: {"source":"A216","lines":[1165,1177],"bytes":3130,"LF":13,"sha256_short12":"f187904c9f53"}
  A216:1178-1217: {"source":"A216","lines":[1178,1217],"bytes":6443,"LF":40,"sha256_short12":"366eede270e6"}
  A216:1218-1257: {"source":"A216","lines":[1218,1257],"bytes":6371,"LF":40,"sha256_short12":"e5a75824b607"}
  A216:1259-1271: {"source":"A216","lines":[1259,1271],"bytes":3130,"LF":13,"sha256_short12":"f187904c9f53"}
  A216:1272-1311: {"source":"A216","lines":[1272,1311],"bytes":6443,"LF":40,"sha256_short12":"5609580508e6"}
  A216:1312-1350: {"source":"A216","lines":[1312,1350],"bytes":6356,"LF":39,"sha256_short12":"fa5b50346b46"}
  B216:189-203: {"source":"B216","lines":[189,203],"bytes":2407,"LF":15,"sha256_short12":"a3d8c7511ffa"}
  B216:204-214: {"source":"B216","lines":[204,214],"bytes":2499,"LF":11,"sha256_short12":"49d5e98aeae1"}
  B216:215-259: {"source":"B216","lines":[215,259],"bytes":7243,"LF":45,"sha256_short12":"e6355aac0216"}
  B216:260-270: {"source":"B216","lines":[260,270],"bytes":3200,"LF":11,"sha256_short12":"0575289c64e6"}
  B216:271-322: {"source":"B216","lines":[271,322],"bytes":8889,"LF":52,"sha256_short12":"45e2072e8e4d"}
  B216:323-333: {"source":"B216","lines":[323,333],"bytes":3200,"LF":11,"sha256_short12":"c76427482e11"}
  B216:334-413: {"source":"B216","lines":[334,413],"bytes":12841,"LF":80,"sha256_short12":"3c7c7188d4da"}
  B216:414-424: {"source":"B216","lines":[414,424],"bytes":3197,"LF":11,"sha256_short12":"62586635dc7b"}
  B216:425-481: {"source":"B216","lines":[425,481],"bytes":9122,"LF":57,"sha256_short12":"8354685af1b0"}
  B216:482-492: {"source":"B216","lines":[482,492],"bytes":3200,"LF":11,"sha256_short12":"1846cb991c29"}
  B216:493-572: {"source":"B216","lines":[493,572],"bytes":12841,"LF":80,"sha256_short12":"1fa783d8d001"}
  B216:573-583: {"source":"B216","lines":[573,583],"bytes":3200,"LF":11,"sha256_short12":"50c4c77361fb"}
  B216:584-640: {"source":"B216","lines":[584,640],"bytes":9122,"LF":57,"sha256_short12":"946024042b16"}
  B216:641-651: {"source":"B216","lines":[641,651],"bytes":3199,"LF":11,"sha256_short12":"8c833250bde6"}
  B216:652-696: {"source":"B216","lines":[652,696],"bytes":7901,"LF":45,"sha256_short12":"9883e0ec1909"}
  B216:697-707: {"source":"B216","lines":[697,707],"bytes":2994,"LF":11,"sha256_short12":"ce072c9ddf71"}
  B216:708-745: {"source":"B216","lines":[708,745],"bytes":6420,"LF":38,"sha256_short12":"36f177110a92"}
  B216:746-783: {"source":"B216","lines":[746,783],"bytes":6344,"LF":38,"sha256_short12":"bf6495a4aff6"}
  B216:784-819: {"source":"B216","lines":[784,819],"bytes":5586,"LF":36,"sha256_short12":"1b46215d2b65"}
  B216:820-857: {"source":"B216","lines":[820,857],"bytes":6268,"LF":38,"sha256_short12":"2241c822f3f2"}
  B216:858-895: {"source":"B216","lines":[858,895],"bytes":6192,"LF":38,"sha256_short12":"3ce74be0375e"}
  B216:896-933: {"source":"B216","lines":[896,933],"bytes":6118,"LF":38,"sha256_short12":"e86bdbce3467"}
  B216:934-940: {"source":"B216","lines":[934,940],"bytes":1457,"LF":7,"sha256_short12":"386ec7b56634"}
  B216:941-947: {"source":"B216","lines":[941,947],"bytes":1457,"LF":7,"sha256_short12":"7b40c9604df2"}
  B216:948-958: {"source":"B216","lines":[948,958],"bytes":3255,"LF":11,"sha256_short12":"ab80b70e3def"}
  B216:959-1006: {"source":"B216","lines":[959,1006],"bytes":8845,"LF":48,"sha256_short12":"c6cf36d0b602"}
  B216:1007-1054: {"source":"B216","lines":[1007,1054],"bytes":8845,"LF":48,"sha256_short12":"51050244e6d3"}
  B216:1055-1102: {"source":"B216","lines":[1055,1102],"bytes":8845,"LF":48,"sha256_short12":"7a5f60545e35"}
  B216:1103-1113: {"source":"B216","lines":[1103,1113],"bytes":3296,"LF":11,"sha256_short12":"2d0323931392"}
  B216:1114-1151: {"source":"B216","lines":[1114,1151],"bytes":7122,"LF":38,"sha256_short12":"ab6741b6da2b"}
  B216:1152-1189: {"source":"B216","lines":[1152,1189],"bytes":7046,"LF":38,"sha256_short12":"2605c81f11c7"}
  B216:1190-1200: {"source":"B216","lines":[1190,1200],"bytes":3296,"LF":11,"sha256_short12":"45d5e0c2248b"}
  B216:1201-1238: {"source":"B216","lines":[1201,1238],"bytes":7122,"LF":38,"sha256_short12":"6303ee119981"}
  B216:1239-1276: {"source":"B216","lines":[1239,1276],"bytes":7046,"LF":38,"sha256_short12":"60414fa8e060"}
  D216:3481-3481: {"source":"D216","lines":[3481,3481],"bytes":3979,"LF":1,"sha256_short12":"9b189beb0875"}
  D216:3482-3482: {"source":"D216","lines":[3482,3482],"bytes":22799,"LF":1,"sha256_short12":"5dbd98959fe0"}
  D216:3484-3643: {"source":"D216","lines":[3484,3643],"bytes":271963,"LF":160,"sha256_short12":"335b1b9c13ba"}
  D216:3645-3652: {"source":"D216","lines":[3645,3652],"bytes":108096,"LF":8,"sha256_short12":"3bf1f6972207"}
  D216:3654-3655: {"source":"D216","lines":[3654,3655],"bytes":12848,"LF":2,"sha256_short12":"7e82ea7f49cb"}
  D216:3657-3720: {"source":"D216","lines":[3657,3720],"bytes":395179,"LF":64,"sha256_short12":"6f98917cf6ed"}
  D216:3721-3721: {"source":"D216","lines":[3721,3721],"bytes":5065,"LF":1,"sha256_short12":"574c2444e024"}
  D216:3723-3734: {"source":"D216","lines":[3723,3734],"bytes":102874,"LF":12,"sha256_short12":"8fbd708a35ac"}
  D216:3735-3735: {"source":"D216","lines":[3735,3735],"bytes":944,"LF":1,"sha256_short12":"f5251389869a"}
  D216:3737-3764: {"source":"D216","lines":[3737,3764],"bytes":109528,"LF":28,"sha256_short12":"24ac40a6313a"}
  D216:3766-3771: {"source":"D216","lines":[3766,3771],"bytes":613793,"LF":6,"sha256_short12":"3974163e9793"}
  E216:2873-2920: {"source":"E216","lines":[2873,2920],"bytes":34592,"LF":48,"sha256_short12":"04a8d261b142"}
  E216:2924-2927: {"source":"E216","lines":[2924,2927],"bytes":11688,"LF":4,"sha256_short12":"56cdd55313cb"}
  E216:2931-2942: {"source":"E216","lines":[2931,2942],"bytes":92529,"LF":12,"sha256_short12":"d8ae3f9243c4"}
  E216:2946-2959: {"source":"E216","lines":[2946,2959],"bytes":29682,"LF":14,"sha256_short12":"b0300ca3c044"}
  E216:2963-2964: {"source":"E216","lines":[2963,2964],"bytes":8296,"LF":2,"sha256_short12":"7df6d66bf315"}
  E216:2968-3031: {"source":"E216","lines":[2968,3031],"bytes":269927,"LF":64,"sha256_short12":"0526653614d3"}
  E216:3035-3071: {"source":"E216","lines":[3035,3071],"bytes":268532,"LF":37,"sha256_short12":"e89039ea9ab0"}
  E216:3075-3089: {"source":"E216","lines":[3075,3089],"bytes":70489,"LF":15,"sha256_short12":"388dee4c1807"}
  E216:3093-3104: {"source":"E216","lines":[3093,3104],"bytes":60130,"LF":12,"sha256_short12":"d66ed90d10c4"}
  E216:3108-3267: {"source":"E216","lines":[3108,3267],"bytes":154764,"LF":160,"sha256_short12":"a8d3aa20fba9"}
  E216:2864-2869: {"source":"E216","lines":[2864,2869],"bytes":2184,"LF":6,"sha256_short12":"15cd8615eee7"}
  RT:23-25: {"source":"RT","lines":[23,25],"bytes":133,"LF":3,"sha256_short12":"566cf8a3a0ef"}
  KT:347-353: {"source":"KT","lines":[347,353],"bytes":280,"LF":7,"sha256_short12":"f1f702b1c3df"}
  BINF:51-57: {"source":"BINF","lines":[51,57],"bytes":184,"LF":7,"sha256_short12":"e41b7de7f099"}
  C279:517-525: {"source":"C279","lines":[517,525],"bytes":4350,"LF":9,"sha256_short12":"6adf0cf96344"}
  C184:73-75: {"source":"C184","lines":[73,75],"bytes":1032,"LF":3,"sha256_short12":"e7d8e910232b"}
  C80:64-66: {"source":"C80","lines":[64,66],"bytes":721,"LF":3,"sha256_short12":"27eb8c3ad3af"}
  C215OLD:181-183: {"source":"C215OLD","lines":[181,183],"bytes":583,"LF":3,"sha256_short12":"2669ada31e4a"}
  A214:919-921: {"source":"A214","lines":[919,921],"bytes":443,"LF":3,"sha256_short12":"5954fbbfa9ae"}
  A214:922-924: {"source":"A214","lines":[922,924],"bytes":445,"LF":3,"sha256_short12":"f77dc286604d"}
  A214:956-958: {"source":"A214","lines":[956,958],"bytes":445,"LF":3,"sha256_short12":"b444bc33002a"}
  A214:959-961: {"source":"A214","lines":[959,961],"bytes":443,"LF":3,"sha256_short12":"566cbd567f08"}
  B214:885-887: {"source":"B214","lines":[885,887],"bytes":464,"LF":3,"sha256_short12":"f70af96c9d9f"}
  B214:888-890: {"source":"B214","lines":[888,890],"bytes":466,"LF":3,"sha256_short12":"95b906ef43cb"}
  B214:922-924: {"source":"B214","lines":[922,924],"bytes":466,"LF":3,"sha256_short12":"3b6e64b2bbda"}
  B214:925-927: {"source":"B214","lines":[925,927],"bytes":464,"LF":3,"sha256_short12":"2f4df1b000b3"}
  C285:931-942: {"source":"C285","lines":[931,942],"bytes":1799,"LF":12,"sha256_short12":"192dfc66a5bb"}
  CT:341-361: {"source":"CT","lines":[341,361],"bytes":733,"LF":21,"sha256_short12":"46d2be11c7ba"}
  D215:4899-4899: {"source":"D215","lines":[4899,4899],"bytes":2790,"LF":1,"sha256_short12":"12a4717fb450"}
  D215:4900-4900: {"source":"D215","lines":[4900,4900],"bytes":2800,"LF":1,"sha256_short12":"441aee00142e"}
  D215:4901-4901: {"source":"D215","lines":[4901,4901],"bytes":2800,"LF":1,"sha256_short12":"f1fe37a4e296"}
  D215:4902-4902: {"source":"D215","lines":[4902,4902],"bytes":2790,"LF":1,"sha256_short12":"4044a8b38cef"}
  E215:4172-4172: {"source":"E215","lines":[4172,4172],"bytes":2560,"LF":1,"sha256_short12":"4f91c8d7771f"}
  E215:4173-4173: {"source":"E215","lines":[4173,4173],"bytes":2570,"LF":1,"sha256_short12":"7f10f656de0d"}
  E215:4174-4174: {"source":"E215","lines":[4174,4174],"bytes":2570,"LF":1,"sha256_short12":"c6066ef19bec"}
  E215:4175-4175: {"source":"E215","lines":[4175,4175],"bytes":2560,"LF":1,"sha256_short12":"66083be8e49a"}
  HL:118-121: {"source":"HL","lines":[118,121],"bytes":87,"LF":4,"sha256_short12":"89640653c8f6"}
  HT:8-10: {"source":"HT","lines":[8,10],"bytes":44,"LF":3,"sha256_short12":"f7b00a8a855f"}
  I215:183-185: {"source":"I215","lines":[183,185],"bytes":1772,"LF":3,"sha256_short12":"517b51b10754"}
  RO:44-52: {"source":"RO","lines":[44,52],"bytes":228,"LF":9,"sha256_short12":"a94164cd57c7"}
  T214:1169-1169: {"source":"T214","lines":[1169,1169],"bytes":102,"LF":1,"sha256_short12":"38d5e4d3ce87"}
  T214:1170-1170: {"source":"T214","lines":[1170,1170],"bytes":104,"LF":1,"sha256_short12":"8a385e9e9b5c"}
  T214:1176-1176: {"source":"T214","lines":[1176,1176],"bytes":104,"LF":1,"sha256_short12":"3a2e62aaf290"}
  T214:1177-1177: {"source":"T214","lines":[1177,1177],"bytes":102,"LF":1,"sha256_short12":"d2990e5533ba"}
  T215:361-363: {"source":"T215","lines":[361,363],"bytes":420,"LF":3,"sha256_short12":"230d67976e89"}
  TD:14-17: {"source":"TD","lines":[14,17],"bytes":128,"LF":4,"sha256_short12":"3e294b8f56bf"}
  A215:620-633: {"source":"A215","lines":[620,633],"bytes":2088,"LF":14,"sha256_short12":"a41fcdaf514f"}
  A215:978-978: {"source":"A215","lines":[978,978],"bytes":171,"LF":1,"sha256_short12":"bd416e4cd65b"}
  A215:981-981: {"source":"A215","lines":[981,981],"bytes":137,"LF":1,"sha256_short12":"97c86f4654b1"}
  A215:982-982: {"source":"A215","lines":[982,982],"bytes":161,"LF":1,"sha256_short12":"050f6bc191a1"}
  A215:983-983: {"source":"A215","lines":[983,983],"bytes":163,"LF":1,"sha256_short12":"798b0cb88c25"}
  A215:987-987: {"source":"A215","lines":[987,987],"bytes":129,"LF":1,"sha256_short12":"1fd170524a7b"}
  A215:990-990: {"source":"A215","lines":[990,990],"bytes":128,"LF":1,"sha256_short12":"8fd0c538ed06"}
  A215:991-991: {"source":"A215","lines":[991,991],"bytes":141,"LF":1,"sha256_short12":"c7dfbf877f62"}
  A215:993-993: {"source":"A215","lines":[993,993],"bytes":1878,"LF":1,"sha256_short12":"a2d5e86e85fc"}
  A215:995-995: {"source":"A215","lines":[995,995],"bytes":206,"LF":1,"sha256_short12":"831393723db7"}
  B215:604-617: {"source":"B215","lines":[604,617],"bytes":2284,"LF":14,"sha256_short12":"ff0880d1cb16"}
  B215:947-947: {"source":"B215","lines":[947,947],"bytes":180,"LF":1,"sha256_short12":"0e85305e17c6"}
  B215:950-950: {"source":"B215","lines":[950,950],"bytes":146,"LF":1,"sha256_short12":"87de1322bc2c"}
  B215:951-951: {"source":"B215","lines":[951,951],"bytes":170,"LF":1,"sha256_short12":"fd24b85878a9"}
  B215:952-952: {"source":"B215","lines":[952,952],"bytes":172,"LF":1,"sha256_short12":"f6c2f4d72bba"}
  B215:956-956: {"source":"B215","lines":[956,956],"bytes":138,"LF":1,"sha256_short12":"bf8f31fae115"}
  B215:959-959: {"source":"B215","lines":[959,959],"bytes":137,"LF":1,"sha256_short12":"b596fabbebf9"}
  B215:960-960: {"source":"B215","lines":[960,960],"bytes":150,"LF":1,"sha256_short12":"faecac346e55"}
  B215:961-961: {"source":"B215","lines":[961,961],"bytes":1889,"LF":1,"sha256_short12":"a9a783849be8"}
  B215:963-963: {"source":"B215","lines":[963,963],"bytes":210,"LF":1,"sha256_short12":"64b783221b2a"}
  BDP:1266-1266: {"source":"BDP","lines":[1266,1266],"bytes":56,"LF":1,"sha256_short12":"098b97065e1c"}
  C285:838-838: {"source":"C285","lines":[838,838],"bytes":468,"LF":1,"sha256_short12":"9d5ee7b6c2e2"}
  ERR:26-39: {"source":"ERR","lines":[26,39],"bytes":245,"LF":14,"sha256_short12":"ff408ff114c8"}
  FS216:60-63: {"source":"FS216","lines":[60,63],"bytes":155,"LF":4,"sha256_short12":"bfb9d7de5aa4"}
  GH:46-61: {"source":"GH","lines":[46,61],"bytes":390,"LF":16,"sha256_short12":"675437598f09"}
  GH:108-117: {"source":"GH","lines":[108,117],"bytes":199,"LF":10,"sha256_short12":"20dc51e41ec4"}
  GHd:159-161: {"source":"GHd","lines":[159,161],"bytes":101,"LF":3,"sha256_short12":"50006d67119f"}
  I215:209-209: {"source":"I215","lines":[209,209],"bytes":1211,"LF":1,"sha256_short12":"ca5c342c28a8"}
  KDEV:7-12: {"source":"KDEV","lines":[7,12],"bytes":236,"LF":6,"sha256_short12":"0e990b9732c0"}
  T215:349-350: {"source":"T215","lines":[349,350],"bytes":321,"LF":2,"sha256_short12":"54c39d9a78cf"}
  C286:795-806: {"source":"C286","lines":[795,806],"bytes":3636,"LF":12,"sha256_short12":"644d94ec3db7"}
  I215:184-184: {"source":"I215","lines":[184,184],"bytes":1770,"LF":1,"sha256_short12":"5ad700343392"}
  C286:808-827: {"source":"C286","lines":[808,827],"bytes":2856,"LF":20,"sha256_short12":"319c3c9382e3"}
  I215:186-203: {"source":"I215","lines":[186,203],"bytes":2160,"LF":18,"sha256_short12":"b61502f864d9"}
  C286:829-843: {"source":"C286","lines":[829,843],"bytes":4645,"LF":15,"sha256_short12":"a45c1057fe21"}
  I215:207-207: {"source":"I215","lines":[207,207],"bytes":1332,"LF":1,"sha256_short12":"f3d70f07312c"}
  C286:845-847: {"source":"C286","lines":[845,847],"bytes":2038,"LF":3,"sha256_short12":"40f51fbafad4"}
  C286:849-857: {"source":"C286","lines":[849,857],"bytes":4703,"LF":9,"sha256_short12":"e141660fccf8"}
  I215:211-211: {"source":"I215","lines":[211,211],"bytes":1980,"LF":1,"sha256_short12":"df738465767f"}
  C286:859-871: {"source":"C286","lines":[859,871],"bytes":3510,"LF":13,"sha256_short12":"dbf18445fc47"}
  I215:213-213: {"source":"I215","lines":[213,213],"bytes":1548,"LF":1,"sha256_short12":"036e46a32931"}
  T215:308-308: {"source":"T215","lines":[308,308],"bytes":171,"LF":1,"sha256_short12":"0ddd437a30ee"}
  T215:350-350: {"source":"T215","lines":[350,350],"bytes":320,"LF":1,"sha256_short12":"2292195d2e7f"}
  A213:1611-1611: {"source":"A213","lines":[1611,1611],"bytes":6,"LF":1,"sha256_short12":"4d472d3ce264"}
  A213:1612-1612: {"source":"A213","lines":[1612,1612],"bytes":357,"LF":1,"sha256_short12":"aec325924ad8"}
  A213:2399-2399: {"source":"A213","lines":[2399,2399],"bytes":6,"LF":1,"sha256_short12":"9b46f50c1a6f"}
  A213:2400-2400: {"source":"A213","lines":[2400,2400],"bytes":4309,"LF":1,"sha256_short12":"038fcf391fce"}
  A213:2463-2463: {"source":"A213","lines":[2463,2463],"bytes":6,"LF":1,"sha256_short12":"6fd9bb3bf162"}
  A213:2464-2464: {"source":"A213","lines":[2464,2464],"bytes":4214,"LF":1,"sha256_short12":"57d95be893d2"}
  A213:2508-2508: {"source":"A213","lines":[2508,2508],"bytes":6,"LF":1,"sha256_short12":"4f7822568ba0"}
  A213:2509-2509: {"source":"A213","lines":[2509,2509],"bytes":5162,"LF":1,"sha256_short12":"98badcb0b664"}
  A213:2553-2553: {"source":"A213","lines":[2553,2553],"bytes":6,"LF":1,"sha256_short12":"d511abcfecf7"}
  A213:2554-2554: {"source":"A213","lines":[2554,2554],"bytes":6048,"LF":1,"sha256_short12":"415ad25e4261"}
  A213:2608-2608: {"source":"A213","lines":[2608,2608],"bytes":7,"LF":1,"sha256_short12":"42f6730b0019"}
  A213:2609-2609: {"source":"A213","lines":[2609,2609],"bytes":1114,"LF":1,"sha256_short12":"a9f154ced0b5"}
  A213:2641-2641: {"source":"A213","lines":[2641,2641],"bytes":7,"LF":1,"sha256_short12":"c98fcb36d06c"}
  A213:2642-2642: {"source":"A213","lines":[2642,2642],"bytes":1434,"LF":1,"sha256_short12":"390011a3c863"}
  A213:2674-2674: {"source":"A213","lines":[2674,2674],"bytes":7,"LF":1,"sha256_short12":"74825ec671a1"}
  A213:2675-2675: {"source":"A213","lines":[2675,2675],"bytes":1770,"LF":1,"sha256_short12":"c98a0d090bbc"}
  A213:2707-2707: {"source":"A213","lines":[2707,2707],"bytes":7,"LF":1,"sha256_short12":"fa3e7546ef75"}
  A213:2708-2708: {"source":"A213","lines":[2708,2708],"bytes":2290,"LF":1,"sha256_short12":"8bf4cb1c6c6d"}
  A213:2762-2762: {"source":"A213","lines":[2762,2762],"bytes":7,"LF":1,"sha256_short12":"a214e6867d12"}
  A213:2763-2763: {"source":"A213","lines":[2763,2763],"bytes":2213,"LF":1,"sha256_short12":"b0b535ff92df"}
  A213:2811-2811: {"source":"A213","lines":[2811,2811],"bytes":7,"LF":1,"sha256_short12":"c5b84072c425"}
  A213:2812-2812: {"source":"A213","lines":[2812,2812],"bytes":2852,"LF":1,"sha256_short12":"90757599edb9"}
  A213:2914-2914: {"source":"A213","lines":[2914,2914],"bytes":7,"LF":1,"sha256_short12":"3a349fd4cc1e"}
  A213:2915-2915: {"source":"A213","lines":[2915,2915],"bytes":1120,"LF":1,"sha256_short12":"a7087d60d401"}
  A213:2947-2947: {"source":"A213","lines":[2947,2947],"bytes":7,"LF":1,"sha256_short12":"7fba46ff65fe"}
  A213:2948-2948: {"source":"A213","lines":[2948,2948],"bytes":686,"LF":1,"sha256_short12":"a750102909ab"}
  A213:2964-2964: {"source":"A213","lines":[2964,2964],"bytes":7,"LF":1,"sha256_short12":"b667bea976c0"}
  A213:2965-2965: {"source":"A213","lines":[2965,2965],"bytes":676,"LF":1,"sha256_short12":"354be52a826d"}
  A213:2974-2974: {"source":"A213","lines":[2974,2974],"bytes":7,"LF":1,"sha256_short12":"4e0a3be3f049"}
  A213:2975-2975: {"source":"A213","lines":[2975,2975],"bytes":892,"LF":1,"sha256_short12":"b487bbc360e3"}
  A214:897-897: {"source":"A214","lines":[897,897],"bytes":209,"LF":1,"sha256_short12":"608368fe2781"}
  A214:897-924: {"source":"A214","lines":[897,924],"bytes":4297,"LF":28,"sha256_short12":"6a1676666c58"}
  A214:898-898: {"source":"A214","lines":[898,898],"bytes":147,"LF":1,"sha256_short12":"3b07c12120d3"}
  A214:899-899: {"source":"A214","lines":[899,899],"bytes":150,"LF":1,"sha256_short12":"057487b86723"}
  A214:900-900: {"source":"A214","lines":[900,900],"bytes":132,"LF":1,"sha256_short12":"526000c31d67"}
  A214:901-901: {"source":"A214","lines":[901,901],"bytes":115,"LF":1,"sha256_short12":"5ddf63f8fe69"}
  A214:902-902: {"source":"A214","lines":[902,902],"bytes":209,"LF":1,"sha256_short12":"6ac30decfb4a"}
  A214:903-903: {"source":"A214","lines":[903,903],"bytes":147,"LF":1,"sha256_short12":"ebae7ddb57d1"}
  A214:904-904: {"source":"A214","lines":[904,904],"bytes":150,"LF":1,"sha256_short12":"96be32207308"}
  A214:905-905: {"source":"A214","lines":[905,905],"bytes":132,"LF":1,"sha256_short12":"ec79667e545f"}
  A214:906-906: {"source":"A214","lines":[906,906],"bytes":116,"LF":1,"sha256_short12":"aa2b13caffd0"}
  A214:907-907: {"source":"A214","lines":[907,907],"bytes":210,"LF":1,"sha256_short12":"b39082df0c7f"}
  A214:908-908: {"source":"A214","lines":[908,908],"bytes":150,"LF":1,"sha256_short12":"f7fc3841e2ce"}
  A214:909-909: {"source":"A214","lines":[909,909],"bytes":152,"LF":1,"sha256_short12":"e78881aaa6dd"}
  A214:910-910: {"source":"A214","lines":[910,910],"bytes":155,"LF":1,"sha256_short12":"439877362305"}
  A214:911-911: {"source":"A214","lines":[911,911],"bytes":168,"LF":1,"sha256_short12":"30fcb501f856"}
  A214:912-912: {"source":"A214","lines":[912,912],"bytes":116,"LF":1,"sha256_short12":"4b49200805cf"}
  A214:913-913: {"source":"A214","lines":[913,913],"bytes":210,"LF":1,"sha256_short12":"2a2f0bdda805"}
  A214:914-914: {"source":"A214","lines":[914,914],"bytes":150,"LF":1,"sha256_short12":"6c0af969cded"}
  A214:915-915: {"source":"A214","lines":[915,915],"bytes":152,"LF":1,"sha256_short12":"fd42771bf600"}
  A214:916-916: {"source":"A214","lines":[916,916],"bytes":155,"LF":1,"sha256_short12":"132c61b5abcf"}
  A214:917-917: {"source":"A214","lines":[917,917],"bytes":168,"LF":1,"sha256_short12":"3c3fe62839f0"}
  A214:918-918: {"source":"A214","lines":[918,918],"bytes":116,"LF":1,"sha256_short12":"19761f26b537"}
  A214:919-919: {"source":"A214","lines":[919,919],"bytes":183,"LF":1,"sha256_short12":"4a26a07c8a10"}
  A214:920-920: {"source":"A214","lines":[920,920],"bytes":153,"LF":1,"sha256_short12":"f93b09cb7f8f"}
  A214:921-921: {"source":"A214","lines":[921,921],"bytes":107,"LF":1,"sha256_short12":"1eeda9728f4e"}
  A214:922-922: {"source":"A214","lines":[922,922],"bytes":183,"LF":1,"sha256_short12":"4e2329304088"}
  A214:923-923: {"source":"A214","lines":[923,923],"bytes":155,"LF":1,"sha256_short12":"fe68203bde35"}
  A214:924-924: {"source":"A214","lines":[924,924],"bytes":107,"LF":1,"sha256_short12":"6f6b934faeee"}
  A214:925-925: {"source":"A214","lines":[925,925],"bytes":211,"LF":1,"sha256_short12":"a1383f0a8f66"}
  A214:926-926: {"source":"A214","lines":[926,926],"bytes":149,"LF":1,"sha256_short12":"dc90559bc37b"}
  A214:927-927: {"source":"A214","lines":[927,927],"bytes":197,"LF":1,"sha256_short12":"8d476ebe6830"}
  A214:928-928: {"source":"A214","lines":[928,928],"bytes":149,"LF":1,"sha256_short12":"c5adab9a5435"}
  A214:929-929: {"source":"A214","lines":[929,929],"bytes":132,"LF":1,"sha256_short12":"4f0fd675fe6d"}
  A214:930-930: {"source":"A214","lines":[930,930],"bytes":149,"LF":1,"sha256_short12":"129ffe038e42"}
  A214:931-931: {"source":"A214","lines":[931,931],"bytes":223,"LF":1,"sha256_short12":"cb4eebef18ad"}
  A214:932-932: {"source":"A214","lines":[932,932],"bytes":197,"LF":1,"sha256_short12":"fca0d2dded3b"}
  A214:933-933: {"source":"A214","lines":[933,933],"bytes":114,"LF":1,"sha256_short12":"c41dc0624c19"}
  A214:934-934: {"source":"A214","lines":[934,934],"bytes":210,"LF":1,"sha256_short12":"dedd242e79dd"}
  A214:934-961: {"source":"A214","lines":[934,961],"bytes":4306,"LF":28,"sha256_short12":"5bdf9fb9f5af"}
  A214:935-935: {"source":"A214","lines":[935,935],"bytes":148,"LF":1,"sha256_short12":"1907ad84de24"}
  A214:936-936: {"source":"A214","lines":[936,936],"bytes":151,"LF":1,"sha256_short12":"25b43913fe21"}
  A214:937-937: {"source":"A214","lines":[937,937],"bytes":133,"LF":1,"sha256_short12":"5fa9d5dea247"}
  A214:938-938: {"source":"A214","lines":[938,938],"bytes":116,"LF":1,"sha256_short12":"de55a82da8b5"}
  A214:939-939: {"source":"A214","lines":[939,939],"bytes":210,"LF":1,"sha256_short12":"58afc2ded77c"}
  A214:940-940: {"source":"A214","lines":[940,940],"bytes":148,"LF":1,"sha256_short12":"20615c0936fc"}
  A214:941-941: {"source":"A214","lines":[941,941],"bytes":151,"LF":1,"sha256_short12":"506e9f2ed2d2"}
  A214:942-942: {"source":"A214","lines":[942,942],"bytes":133,"LF":1,"sha256_short12":"65625eb90bca"}
  A214:943-943: {"source":"A214","lines":[943,943],"bytes":116,"LF":1,"sha256_short12":"fc96218e0784"}
  A214:944-944: {"source":"A214","lines":[944,944],"bytes":210,"LF":1,"sha256_short12":"a209a34311e0"}
  A214:945-945: {"source":"A214","lines":[945,945],"bytes":150,"LF":1,"sha256_short12":"4bd7c2a1caf9"}
  A214:946-946: {"source":"A214","lines":[946,946],"bytes":152,"LF":1,"sha256_short12":"98335944a338"}
  A214:947-947: {"source":"A214","lines":[947,947],"bytes":155,"LF":1,"sha256_short12":"67a7366da0ba"}
  A214:948-948: {"source":"A214","lines":[948,948],"bytes":168,"LF":1,"sha256_short12":"9ba3a45df50a"}
  A214:949-949: {"source":"A214","lines":[949,949],"bytes":116,"LF":1,"sha256_short12":"28bd6fd24282"}
  A214:950-950: {"source":"A214","lines":[950,950],"bytes":210,"LF":1,"sha256_short12":"889a817443f8"}
  A214:951-951: {"source":"A214","lines":[951,951],"bytes":150,"LF":1,"sha256_short12":"38b96049ef7a"}
  A214:952-952: {"source":"A214","lines":[952,952],"bytes":152,"LF":1,"sha256_short12":"0e8debbd9615"}
  A214:953-953: {"source":"A214","lines":[953,953],"bytes":155,"LF":1,"sha256_short12":"0c9378feaad9"}
  A214:954-954: {"source":"A214","lines":[954,954],"bytes":168,"LF":1,"sha256_short12":"6534c7e92302"}
  A214:955-955: {"source":"A214","lines":[955,955],"bytes":116,"LF":1,"sha256_short12":"c9ca8ca137b6"}
  A214:956-956: {"source":"A214","lines":[956,956],"bytes":183,"LF":1,"sha256_short12":"152c8b5e8a0d"}
  A214:957-957: {"source":"A214","lines":[957,957],"bytes":155,"LF":1,"sha256_short12":"d8b3acffddfb"}
  A214:958-958: {"source":"A214","lines":[958,958],"bytes":107,"LF":1,"sha256_short12":"78778a9c8bf7"}
  A214:959-959: {"source":"A214","lines":[959,959],"bytes":183,"LF":1,"sha256_short12":"d4229f46ecad"}
  A214:960-960: {"source":"A214","lines":[960,960],"bytes":153,"LF":1,"sha256_short12":"3d5490d07cbf"}
  A214:961-961: {"source":"A214","lines":[961,961],"bytes":107,"LF":1,"sha256_short12":"a92b9f9d0532"}
  A214:965-965: {"source":"A214","lines":[965,965],"bytes":209,"LF":1,"sha256_short12":"cbd663e2a578"}
  A214:966-966: {"source":"A214","lines":[966,966],"bytes":149,"LF":1,"sha256_short12":"64eabf4ebbb9"}
  A214:967-967: {"source":"A214","lines":[967,967],"bytes":151,"LF":1,"sha256_short12":"2278edd8488f"}
  A214:968-968: {"source":"A214","lines":[968,968],"bytes":155,"LF":1,"sha256_short12":"b29157e01f8f"}
  A214:969-969: {"source":"A214","lines":[969,969],"bytes":167,"LF":1,"sha256_short12":"934c6047840e"}
  A214:970-970: {"source":"A214","lines":[970,970],"bytes":114,"LF":1,"sha256_short12":"bbfdc235a9d2"}
  A214:971-971: {"source":"A214","lines":[971,971],"bytes":209,"LF":1,"sha256_short12":"cb8223f51655"}
  A214:972-972: {"source":"A214","lines":[972,972],"bytes":149,"LF":1,"sha256_short12":"6f357ad5b6be"}
  A214:973-973: {"source":"A214","lines":[973,973],"bytes":151,"LF":1,"sha256_short12":"02f3ad2b8176"}
  A214:974-974: {"source":"A214","lines":[974,974],"bytes":156,"LF":1,"sha256_short12":"3cf14807594c"}
  A214:975-975: {"source":"A214","lines":[975,975],"bytes":169,"LF":1,"sha256_short12":"19a966f89cef"}
  A214:976-976: {"source":"A214","lines":[976,976],"bytes":116,"LF":1,"sha256_short12":"f0828c9c81cd"}
  A215:611-611: {"source":"A215","lines":[611,611],"bytes":164,"LF":1,"sha256_short12":"2d920eb3c8ef"}
  A215:612-612: {"source":"A215","lines":[612,612],"bytes":113,"LF":1,"sha256_short12":"9ecdc7a4460f"}
  A215:613-613: {"source":"A215","lines":[613,613],"bytes":135,"LF":1,"sha256_short12":"09b6af80dcb1"}
  A215:614-614: {"source":"A215","lines":[614,614],"bytes":133,"LF":1,"sha256_short12":"93214881cdf2"}
  A215:616-616: {"source":"A215","lines":[616,616],"bytes":1876,"LF":1,"sha256_short12":"569601852a0f"}
  A215:617-617: {"source":"A215","lines":[617,617],"bytes":1878,"LF":1,"sha256_short12":"a2d5e86e85fc"}
  A215:618-618: {"source":"A215","lines":[618,618],"bytes":1902,"LF":1,"sha256_short12":"38342f97415e"}
  A215:620-620: {"source":"A215","lines":[620,620],"bytes":245,"LF":1,"sha256_short12":"83476fe8a4a9"}
  A215:621-621: {"source":"A215","lines":[621,621],"bytes":144,"LF":1,"sha256_short12":"4d0c0522874d"}
  A215:622-622: {"source":"A215","lines":[622,622],"bytes":144,"LF":1,"sha256_short12":"b18746d5faec"}
  A215:623-623: {"source":"A215","lines":[623,623],"bytes":143,"LF":1,"sha256_short12":"781f90bfbc5a"}
  A215:624-624: {"source":"A215","lines":[624,624],"bytes":150,"LF":1,"sha256_short12":"9724de168415"}
  A215:625-625: {"source":"A215","lines":[625,625],"bytes":137,"LF":1,"sha256_short12":"2c77dbf7c4dd"}
  A215:626-626: {"source":"A215","lines":[626,626],"bytes":127,"LF":1,"sha256_short12":"6eaed8b4536e"}
  A215:627-627: {"source":"A215","lines":[627,627],"bytes":142,"LF":1,"sha256_short12":"e037776e98ab"}
  A215:628-628: {"source":"A215","lines":[628,628],"bytes":129,"LF":1,"sha256_short12":"f4ebc7230455"}
  A215:629-629: {"source":"A215","lines":[629,629],"bytes":156,"LF":1,"sha256_short12":"b17524b9ebbd"}
  A215:630-630: {"source":"A215","lines":[630,630],"bytes":155,"LF":1,"sha256_short12":"50d48d95e6d2"}
  A215:631-631: {"source":"A215","lines":[631,631],"bytes":136,"LF":1,"sha256_short12":"5abd7474c10c"}
  A215:632-632: {"source":"A215","lines":[632,632],"bytes":119,"LF":1,"sha256_short12":"137ab17dbdd5"}
  A215:633-633: {"source":"A215","lines":[633,633],"bytes":161,"LF":1,"sha256_short12":"1cccdaa6629c"}
  A215:676-676: {"source":"A215","lines":[676,676],"bytes":165,"LF":1,"sha256_short12":"ccfff5255670"}
  A215:677-677: {"source":"A215","lines":[677,677],"bytes":113,"LF":1,"sha256_short12":"9ecdc7a4460f"}
  A215:678-678: {"source":"A215","lines":[678,678],"bytes":136,"LF":1,"sha256_short12":"38476f442f7c"}
  A215:679-679: {"source":"A215","lines":[679,679],"bytes":133,"LF":1,"sha256_short12":"93214881cdf2"}
  A215:681-681: {"source":"A215","lines":[681,681],"bytes":1876,"LF":1,"sha256_short12":"569601852a0f"}
  A215:682-682: {"source":"A215","lines":[682,682],"bytes":1887,"LF":1,"sha256_short12":"738c266086fd"}
  A215:683-683: {"source":"A215","lines":[683,683],"bytes":1911,"LF":1,"sha256_short12":"3b73bf3a510a"}
  A215:685-685: {"source":"A215","lines":[685,685],"bytes":245,"LF":1,"sha256_short12":"83476fe8a4a9"}
  A215:686-686: {"source":"A215","lines":[686,686],"bytes":144,"LF":1,"sha256_short12":"4d0c0522874d"}
  A215:687-687: {"source":"A215","lines":[687,687],"bytes":144,"LF":1,"sha256_short12":"b18746d5faec"}
  A215:688-688: {"source":"A215","lines":[688,688],"bytes":143,"LF":1,"sha256_short12":"781f90bfbc5a"}
  A215:689-689: {"source":"A215","lines":[689,689],"bytes":150,"LF":1,"sha256_short12":"9724de168415"}
  A215:690-690: {"source":"A215","lines":[690,690],"bytes":137,"LF":1,"sha256_short12":"2c77dbf7c4dd"}
  A215:691-691: {"source":"A215","lines":[691,691],"bytes":127,"LF":1,"sha256_short12":"6eaed8b4536e"}
  A215:692-692: {"source":"A215","lines":[692,692],"bytes":142,"LF":1,"sha256_short12":"e037776e98ab"}
  A215:693-693: {"source":"A215","lines":[693,693],"bytes":130,"LF":1,"sha256_short12":"34d6581fae4f"}
  A215:694-694: {"source":"A215","lines":[694,694],"bytes":157,"LF":1,"sha256_short12":"459a67defe42"}
  A215:695-695: {"source":"A215","lines":[695,695],"bytes":156,"LF":1,"sha256_short12":"355bc293254a"}
  A215:696-696: {"source":"A215","lines":[696,696],"bytes":135,"LF":1,"sha256_short12":"13cc8e1d42bc"}
  A215:697-697: {"source":"A215","lines":[697,697],"bytes":208,"LF":1,"sha256_short12":"e0b15074cef9"}
  A215:698-698: {"source":"A215","lines":[698,698],"bytes":182,"LF":1,"sha256_short12":"db0eaaa9234e"}
  A215:699-699: {"source":"A215","lines":[699,699],"bytes":193,"LF":1,"sha256_short12":"0a943da9292a"}
  A215:700-700: {"source":"A215","lines":[700,700],"bytes":126,"LF":1,"sha256_short12":"8dcc5d7b8c67"}
  A215:701-701: {"source":"A215","lines":[701,701],"bytes":150,"LF":1,"sha256_short12":"73c4db20a8a7"}
  A215:702-702: {"source":"A215","lines":[702,702],"bytes":174,"LF":1,"sha256_short12":"7ad8e112d936"}
  A215:703-703: {"source":"A215","lines":[703,703],"bytes":176,"LF":1,"sha256_short12":"3a47bb23915b"}
  A215:704-704: {"source":"A215","lines":[704,704],"bytes":166,"LF":1,"sha256_short12":"acc88f67a049"}
  A215:705-705: {"source":"A215","lines":[705,705],"bytes":144,"LF":1,"sha256_short12":"cf9f1e507a58"}
  A215:706-706: {"source":"A215","lines":[706,706],"bytes":241,"LF":1,"sha256_short12":"2299162b4e7a"}
  A215:707-707: {"source":"A215","lines":[707,707],"bytes":141,"LF":1,"sha256_short12":"6688257d6e2a"}
  A215:708-708: {"source":"A215","lines":[708,708],"bytes":123,"LF":1,"sha256_short12":"5dcb132e3271"}
  A215:709-709: {"source":"A215","lines":[709,709],"bytes":145,"LF":1,"sha256_short12":"5dc3d35ffc2f"}
  A215:710-710: {"source":"A215","lines":[710,710],"bytes":140,"LF":1,"sha256_short12":"9716c444d996"}
  A215:711-711: {"source":"A215","lines":[711,711],"bytes":153,"LF":1,"sha256_short12":"f363056c6d14"}
  A215:712-712: {"source":"A215","lines":[712,712],"bytes":132,"LF":1,"sha256_short12":"11136eb14b6c"}
  A215:713-713: {"source":"A215","lines":[713,713],"bytes":161,"LF":1,"sha256_short12":"cf415a598271"}
  A215:746-746: {"source":"A215","lines":[746,746],"bytes":182,"LF":1,"sha256_short12":"0fb72bdfb4d5"}
  A215:747-747: {"source":"A215","lines":[747,747],"bytes":270,"LF":1,"sha256_short12":"3347c1f089c5"}
  A215:748-748: {"source":"A215","lines":[748,748],"bytes":142,"LF":1,"sha256_short12":"417ae2c3f0ce"}
  A215:749-749: {"source":"A215","lines":[749,749],"bytes":134,"LF":1,"sha256_short12":"894d86da5195"}
  A215:750-750: {"source":"A215","lines":[750,750],"bytes":145,"LF":1,"sha256_short12":"60a074cde163"}
  A215:751-751: {"source":"A215","lines":[751,751],"bytes":140,"LF":1,"sha256_short12":"d97ff3d2c64b"}
  A215:753-753: {"source":"A215","lines":[753,753],"bytes":1876,"LF":1,"sha256_short12":"569601852a0f"}
  A215:754-754: {"source":"A215","lines":[754,754],"bytes":1925,"LF":1,"sha256_short12":"7ad39014baf7"}
  A215:755-755: {"source":"A215","lines":[755,755],"bytes":1958,"LF":1,"sha256_short12":"caa99280e754"}
  A215:756-756: {"source":"A215","lines":[756,756],"bytes":1982,"LF":1,"sha256_short12":"02b1ca1112ec"}
  A215:758-758: {"source":"A215","lines":[758,758],"bytes":245,"LF":1,"sha256_short12":"83476fe8a4a9"}
  A215:759-759: {"source":"A215","lines":[759,759],"bytes":144,"LF":1,"sha256_short12":"4d0c0522874d"}
  A215:760-760: {"source":"A215","lines":[760,760],"bytes":144,"LF":1,"sha256_short12":"b18746d5faec"}
  A215:761-761: {"source":"A215","lines":[761,761],"bytes":143,"LF":1,"sha256_short12":"781f90bfbc5a"}
  A215:762-762: {"source":"A215","lines":[762,762],"bytes":150,"LF":1,"sha256_short12":"9724de168415"}
  A215:763-763: {"source":"A215","lines":[763,763],"bytes":137,"LF":1,"sha256_short12":"2c77dbf7c4dd"}
  A215:764-764: {"source":"A215","lines":[764,764],"bytes":127,"LF":1,"sha256_short12":"6eaed8b4536e"}
  A215:765-765: {"source":"A215","lines":[765,765],"bytes":142,"LF":1,"sha256_short12":"e037776e98ab"}
  A215:766-766: {"source":"A215","lines":[766,766],"bytes":139,"LF":1,"sha256_short12":"212241abd1f7"}
  A215:767-767: {"source":"A215","lines":[767,767],"bytes":166,"LF":1,"sha256_short12":"e955cdc1c0aa"}
  A215:768-768: {"source":"A215","lines":[768,768],"bytes":165,"LF":1,"sha256_short12":"a449d3b18025"}
  A215:769-769: {"source":"A215","lines":[769,769],"bytes":135,"LF":1,"sha256_short12":"13cc8e1d42bc"}
  A215:770-770: {"source":"A215","lines":[770,770],"bytes":208,"LF":1,"sha256_short12":"e0b15074cef9"}
  A215:771-771: {"source":"A215","lines":[771,771],"bytes":182,"LF":1,"sha256_short12":"db0eaaa9234e"}
  A215:772-772: {"source":"A215","lines":[772,772],"bytes":193,"LF":1,"sha256_short12":"0a943da9292a"}
  A215:773-773: {"source":"A215","lines":[773,773],"bytes":126,"LF":1,"sha256_short12":"8dcc5d7b8c67"}
  A215:774-774: {"source":"A215","lines":[774,774],"bytes":150,"LF":1,"sha256_short12":"73c4db20a8a7"}
  A215:775-775: {"source":"A215","lines":[775,775],"bytes":174,"LF":1,"sha256_short12":"7ad8e112d936"}
  A215:776-776: {"source":"A215","lines":[776,776],"bytes":176,"LF":1,"sha256_short12":"3a47bb23915b"}
  A215:777-777: {"source":"A215","lines":[777,777],"bytes":166,"LF":1,"sha256_short12":"acc88f67a049"}
  A215:778-778: {"source":"A215","lines":[778,778],"bytes":144,"LF":1,"sha256_short12":"cf9f1e507a58"}
  A215:779-779: {"source":"A215","lines":[779,779],"bytes":241,"LF":1,"sha256_short12":"2299162b4e7a"}
  A215:780-780: {"source":"A215","lines":[780,780],"bytes":141,"LF":1,"sha256_short12":"6688257d6e2a"}
  A215:781-781: {"source":"A215","lines":[781,781],"bytes":123,"LF":1,"sha256_short12":"5dcb132e3271"}
  A215:782-782: {"source":"A215","lines":[782,782],"bytes":145,"LF":1,"sha256_short12":"5dc3d35ffc2f"}
  A215:783-783: {"source":"A215","lines":[783,783],"bytes":140,"LF":1,"sha256_short12":"9716c444d996"}
  A215:784-784: {"source":"A215","lines":[784,784],"bytes":153,"LF":1,"sha256_short12":"f363056c6d14"}
  A215:785-785: {"source":"A215","lines":[785,785],"bytes":132,"LF":1,"sha256_short12":"11136eb14b6c"}
  A215:786-786: {"source":"A215","lines":[786,786],"bytes":161,"LF":1,"sha256_short12":"cf415a598271"}
  A215:790-790: {"source":"A215","lines":[790,790],"bytes":172,"LF":1,"sha256_short12":"201c2b4b4bff"}
  A215:791-791: {"source":"A215","lines":[791,791],"bytes":260,"LF":1,"sha256_short12":"298c5391b8ad"}
  A215:792-792: {"source":"A215","lines":[792,792],"bytes":131,"LF":1,"sha256_short12":"27241f7fdf87"}
  A215:793-793: {"source":"A215","lines":[793,793],"bytes":134,"LF":1,"sha256_short12":"894d86da5195"}
  A215:794-794: {"source":"A215","lines":[794,794],"bytes":135,"LF":1,"sha256_short12":"deb9d3b4bb40"}
  A215:795-795: {"source":"A215","lines":[795,795],"bytes":140,"LF":1,"sha256_short12":"d97ff3d2c64b"}
  A215:797-797: {"source":"A215","lines":[797,797],"bytes":1876,"LF":1,"sha256_short12":"569601852a0f"}
  A215:798-798: {"source":"A215","lines":[798,798],"bytes":1911,"LF":1,"sha256_short12":"3886451f253d"}
  A215:799-799: {"source":"A215","lines":[799,799],"bytes":1888,"LF":1,"sha256_short12":"d310cc0ab575"}
  A215:800-800: {"source":"A215","lines":[800,800],"bytes":1912,"LF":1,"sha256_short12":"cdb42428a6fb"}
  A215:802-802: {"source":"A215","lines":[802,802],"bytes":245,"LF":1,"sha256_short12":"83476fe8a4a9"}
  A215:803-803: {"source":"A215","lines":[803,803],"bytes":144,"LF":1,"sha256_short12":"4d0c0522874d"}
  A215:804-804: {"source":"A215","lines":[804,804],"bytes":144,"LF":1,"sha256_short12":"b18746d5faec"}
  A215:805-805: {"source":"A215","lines":[805,805],"bytes":143,"LF":1,"sha256_short12":"781f90bfbc5a"}
  A215:806-806: {"source":"A215","lines":[806,806],"bytes":150,"LF":1,"sha256_short12":"9724de168415"}
  A215:807-807: {"source":"A215","lines":[807,807],"bytes":137,"LF":1,"sha256_short12":"2c77dbf7c4dd"}
  A215:808-808: {"source":"A215","lines":[808,808],"bytes":127,"LF":1,"sha256_short12":"6eaed8b4536e"}
  A215:809-809: {"source":"A215","lines":[809,809],"bytes":142,"LF":1,"sha256_short12":"e037776e98ab"}
  A215:810-810: {"source":"A215","lines":[810,810],"bytes":129,"LF":1,"sha256_short12":"dc667e538780"}
  A215:811-811: {"source":"A215","lines":[811,811],"bytes":156,"LF":1,"sha256_short12":"6288ce1308d4"}
  A215:812-812: {"source":"A215","lines":[812,812],"bytes":155,"LF":1,"sha256_short12":"1c71d07b7d7a"}
  A215:813-813: {"source":"A215","lines":[813,813],"bytes":135,"LF":1,"sha256_short12":"13cc8e1d42bc"}
  A215:814-814: {"source":"A215","lines":[814,814],"bytes":208,"LF":1,"sha256_short12":"e0b15074cef9"}
  A215:815-815: {"source":"A215","lines":[815,815],"bytes":182,"LF":1,"sha256_short12":"db0eaaa9234e"}
  A215:816-816: {"source":"A215","lines":[816,816],"bytes":193,"LF":1,"sha256_short12":"0a943da9292a"}
  A215:817-817: {"source":"A215","lines":[817,817],"bytes":126,"LF":1,"sha256_short12":"8dcc5d7b8c67"}
  A215:818-818: {"source":"A215","lines":[818,818],"bytes":150,"LF":1,"sha256_short12":"73c4db20a8a7"}
  A215:819-819: {"source":"A215","lines":[819,819],"bytes":174,"LF":1,"sha256_short12":"7ad8e112d936"}
  A215:820-820: {"source":"A215","lines":[820,820],"bytes":163,"LF":1,"sha256_short12":"67a22e66bbb0"}
  A215:821-821: {"source":"A215","lines":[821,821],"bytes":153,"LF":1,"sha256_short12":"c2e557614216"}
  A215:822-822: {"source":"A215","lines":[822,822],"bytes":131,"LF":1,"sha256_short12":"1b453f01ae6b"}
  A215:823-823: {"source":"A215","lines":[823,823],"bytes":242,"LF":1,"sha256_short12":"6acd2741ca76"}
  A215:824-824: {"source":"A215","lines":[824,824],"bytes":142,"LF":1,"sha256_short12":"e58942953a80"}
  A215:825-825: {"source":"A215","lines":[825,825],"bytes":124,"LF":1,"sha256_short12":"eae4c8f87eba"}
  A215:826-826: {"source":"A215","lines":[826,826],"bytes":152,"LF":1,"sha256_short12":"67f1a83b1896"}
  A215:827-827: {"source":"A215","lines":[827,827],"bytes":131,"LF":1,"sha256_short12":"57cabe4e8588"}
  A215:828-828: {"source":"A215","lines":[828,828],"bytes":161,"LF":1,"sha256_short12":"3514ec29ff34"}
  A215:885-885: {"source":"A215","lines":[885,885],"bytes":332,"LF":1,"sha256_short12":"a09e8c8c179d"}
  A215:886-886: {"source":"A215","lines":[886,886],"bytes":445,"LF":1,"sha256_short12":"c8fbef98660c"}
  A215:887-887: {"source":"A215","lines":[887,887],"bytes":346,"LF":1,"sha256_short12":"5dc593e4eb19"}
  A215:888-888: {"source":"A215","lines":[888,888],"bytes":240,"LF":1,"sha256_short12":"ea7f37c428d9"}
  A215:889-889: {"source":"A215","lines":[889,889],"bytes":247,"LF":1,"sha256_short12":"cc4ed9a2a6fc"}
  A215:890-890: {"source":"A215","lines":[890,890],"bytes":249,"LF":1,"sha256_short12":"847e6451536a"}
  A215:891-891: {"source":"A215","lines":[891,891],"bytes":240,"LF":1,"sha256_short12":"10203e29eed4"}
  A215:892-892: {"source":"A215","lines":[892,892],"bytes":243,"LF":1,"sha256_short12":"c06b6beaceef"}
  A215:901-901: {"source":"A215","lines":[901,901],"bytes":332,"LF":1,"sha256_short12":"50d8e75b870e"}
  A215:902-902: {"source":"A215","lines":[902,902],"bytes":447,"LF":1,"sha256_short12":"377cf0cffc95"}
  A215:903-903: {"source":"A215","lines":[903,903],"bytes":238,"LF":1,"sha256_short12":"61fb7328760e"}
  A215:904-904: {"source":"A215","lines":[904,904],"bytes":462,"LF":1,"sha256_short12":"a9f524477e13"}
  A215:905-905: {"source":"A215","lines":[905,905],"bytes":234,"LF":1,"sha256_short12":"64c5aea39bb2"}
  A215:906-906: {"source":"A215","lines":[906,906],"bytes":516,"LF":1,"sha256_short12":"5a414af62cbb"}
  A215:907-907: {"source":"A215","lines":[907,907],"bytes":240,"LF":1,"sha256_short12":"27b574c5db98"}
  A215:908-908: {"source":"A215","lines":[908,908],"bytes":430,"LF":1,"sha256_short12":"363eaf06a83d"}
  A215:917-917: {"source":"A215","lines":[917,917],"bytes":332,"LF":1,"sha256_short12":"6b49407fc241"}
  A215:918-918: {"source":"A215","lines":[918,918],"bytes":465,"LF":1,"sha256_short12":"0663d4a0446c"}
  A215:919-919: {"source":"A215","lines":[919,919],"bytes":238,"LF":1,"sha256_short12":"8b3fd4f389cc"}
  A215:920-920: {"source":"A215","lines":[920,920],"bytes":462,"LF":1,"sha256_short12":"157dff835d1f"}
  A215:921-921: {"source":"A215","lines":[921,921],"bytes":234,"LF":1,"sha256_short12":"aa9ddf732379"}
  A215:922-922: {"source":"A215","lines":[922,922],"bytes":516,"LF":1,"sha256_short12":"75ccb8b82e0e"}
  A215:923-923: {"source":"A215","lines":[923,923],"bytes":240,"LF":1,"sha256_short12":"2fa65410b9bc"}
  A215:924-924: {"source":"A215","lines":[924,924],"bytes":430,"LF":1,"sha256_short12":"b538ce51eaac"}
  A215:925-925: {"source":"A215","lines":[925,925],"bytes":332,"LF":1,"sha256_short12":"885e063b9b0d"}
  A215:926-926: {"source":"A215","lines":[926,926],"bytes":445,"LF":1,"sha256_short12":"fe5b521e6742"}
  A215:927-927: {"source":"A215","lines":[927,927],"bytes":238,"LF":1,"sha256_short12":"4b22a37008e0"}
  A215:928-928: {"source":"A215","lines":[928,928],"bytes":449,"LF":1,"sha256_short12":"5e84760aa568"}
  A215:929-929: {"source":"A215","lines":[929,929],"bytes":425,"LF":1,"sha256_short12":"c010224e42ca"}
  A215:930-930: {"source":"A215","lines":[930,930],"bytes":236,"LF":1,"sha256_short12":"70201bddb4d7"}
  A215:931-931: {"source":"A215","lines":[931,931],"bytes":426,"LF":1,"sha256_short12":"894ce1e777c5"}
  A215:932-932: {"source":"A215","lines":[932,932],"bytes":243,"LF":1,"sha256_short12":"554f514cccae"}
  A215:944-944: {"source":"A215","lines":[944,944],"bytes":164,"LF":1,"sha256_short12":"2d920eb3c8ef"}
  A215:945-945: {"source":"A215","lines":[945,945],"bytes":113,"LF":1,"sha256_short12":"9ecdc7a4460f"}
  A215:946-946: {"source":"A215","lines":[946,946],"bytes":135,"LF":1,"sha256_short12":"09b6af80dcb1"}
  A215:947-947: {"source":"A215","lines":[947,947],"bytes":133,"LF":1,"sha256_short12":"93214881cdf2"}
  A215:948-948: {"source":"A215","lines":[948,948],"bytes":171,"LF":1,"sha256_short12":"6a4e465fb71a"}
  A215:949-949: {"source":"A215","lines":[949,949],"bytes":260,"LF":1,"sha256_short12":"25796710485d"}
  A215:950-950: {"source":"A215","lines":[950,950],"bytes":131,"LF":1,"sha256_short12":"59933dc41c64"}
  A215:951-951: {"source":"A215","lines":[951,951],"bytes":134,"LF":1,"sha256_short12":"63b49442e4fc"}
  A215:952-952: {"source":"A215","lines":[952,952],"bytes":134,"LF":1,"sha256_short12":"46ab89b8284f"}
  A215:953-953: {"source":"A215","lines":[953,953],"bytes":141,"LF":1,"sha256_short12":"e7d01194fc4a"}
  A215:954-954: {"source":"A215","lines":[954,954],"bytes":173,"LF":1,"sha256_short12":"49bd4a0f79ce"}
  A215:955-955: {"source":"A215","lines":[955,955],"bytes":262,"LF":1,"sha256_short12":"8ef6f012aaa2"}
  A215:956-956: {"source":"A215","lines":[956,956],"bytes":134,"LF":1,"sha256_short12":"9d41fdfbb261"}
  A215:957-957: {"source":"A215","lines":[957,957],"bytes":135,"LF":1,"sha256_short12":"15bb2aedbf55"}
  A215:958-958: {"source":"A215","lines":[958,958],"bytes":136,"LF":1,"sha256_short12":"20e65015c4d7"}
  A215:959-959: {"source":"A215","lines":[959,959],"bytes":141,"LF":1,"sha256_short12":"bb2447e24066"}
  A215:960-960: {"source":"A215","lines":[960,960],"bytes":165,"LF":1,"sha256_short12":"11a957cfd4bc"}
  A215:961-961: {"source":"A215","lines":[961,961],"bytes":114,"LF":1,"sha256_short12":"1af27c64632f"}
  A215:962-962: {"source":"A215","lines":[962,962],"bytes":136,"LF":1,"sha256_short12":"f01ee92f6946"}
  A215:963-963: {"source":"A215","lines":[963,963],"bytes":134,"LF":1,"sha256_short12":"92f2b121a680"}
  A215:965-965: {"source":"A215","lines":[965,965],"bytes":1876,"LF":1,"sha256_short12":"569601852a0f"}
  A215:966-966: {"source":"A215","lines":[966,966],"bytes":1878,"LF":1,"sha256_short12":"a2d5e86e85fc"}
  A215:967-967: {"source":"A215","lines":[967,967],"bytes":1908,"LF":1,"sha256_short12":"e6015d5f9c30"}
  A215:968-968: {"source":"A215","lines":[968,968],"bytes":1882,"LF":1,"sha256_short12":"4a9582e1a415"}
  A215:969-969: {"source":"A215","lines":[969,969],"bytes":1908,"LF":1,"sha256_short12":"cfcefd451254"}
  A215:970-970: {"source":"A215","lines":[970,970],"bytes":1885,"LF":1,"sha256_short12":"5cececfa29b5"}
  A215:971-971: {"source":"A215","lines":[971,971],"bytes":1885,"LF":1,"sha256_short12":"5ab2fc15fafb"}
  A215:977-977: {"source":"A215","lines":[977,977],"bytes":195,"LF":1,"sha256_short12":"9f65f3b0ffca"}
  A215:979-979: {"source":"A215","lines":[979,979],"bytes":180,"LF":1,"sha256_short12":"c66555fbd6b0"}
  A215:980-980: {"source":"A215","lines":[980,980],"bytes":113,"LF":1,"sha256_short12":"fb86dd13a7f5"}
  A215:984-984: {"source":"A215","lines":[984,984],"bytes":153,"LF":1,"sha256_short12":"00082472412e"}
  A215:985-985: {"source":"A215","lines":[985,985],"bytes":131,"LF":1,"sha256_short12":"2ae82a6e5a14"}
  A215:986-986: {"source":"A215","lines":[986,986],"bytes":229,"LF":1,"sha256_short12":"f9c200ca3bce"}
  A215:988-988: {"source":"A215","lines":[988,988],"bytes":111,"LF":1,"sha256_short12":"0ad665396b0e"}
  A215:989-989: {"source":"A215","lines":[989,989],"bytes":133,"LF":1,"sha256_short12":"9949e136a7bc"}
  A215:994-994: {"source":"A215","lines":[994,994],"bytes":1887,"LF":1,"sha256_short12":"9fb5025c22a4"}
  B213:1617-1617: {"source":"B213","lines":[1617,1617],"bytes":358,"LF":1,"sha256_short12":"7607dfa9c984"}
  B213:2403-2403: {"source":"B213","lines":[2403,2403],"bytes":4310,"LF":1,"sha256_short12":"0a55c7861e37"}
  B213:2465-2465: {"source":"B213","lines":[2465,2465],"bytes":4215,"LF":1,"sha256_short12":"f2f2883b93dd"}
  B213:2508-2508: {"source":"B213","lines":[2508,2508],"bytes":5163,"LF":1,"sha256_short12":"ca292aad4c34"}
  B213:2551-2551: {"source":"B213","lines":[2551,2551],"bytes":6049,"LF":1,"sha256_short12":"344a42ebfdce"}
  B213:2604-2604: {"source":"B213","lines":[2604,2604],"bytes":1116,"LF":1,"sha256_short12":"6cf6a0a9b0cc"}
  B213:2635-2635: {"source":"B213","lines":[2635,2635],"bytes":1436,"LF":1,"sha256_short12":"6032eb31120d"}
  B213:2666-2666: {"source":"B213","lines":[2666,2666],"bytes":1772,"LF":1,"sha256_short12":"9e878edfb957"}
  B213:2697-2697: {"source":"B213","lines":[2697,2697],"bytes":2292,"LF":1,"sha256_short12":"be68276fdc19"}
  B213:2750-2750: {"source":"B213","lines":[2750,2750],"bytes":2215,"LF":1,"sha256_short12":"b3d5c0538552"}
  B213:2797-2797: {"source":"B213","lines":[2797,2797],"bytes":2854,"LF":1,"sha256_short12":"9728bb54a619"}
  B213:2898-2898: {"source":"B213","lines":[2898,2898],"bytes":1122,"LF":1,"sha256_short12":"062d3bae8995"}
  B213:2929-2929: {"source":"B213","lines":[2929,2929],"bytes":688,"LF":1,"sha256_short12":"b28dba27d9d3"}
  B213:2944-2944: {"source":"B213","lines":[2944,2944],"bytes":678,"LF":1,"sha256_short12":"b24f40d55240"}
  B213:2952-2952: {"source":"B213","lines":[2952,2952],"bytes":894,"LF":1,"sha256_short12":"b1510d509796"}
  B214:863-863: {"source":"B214","lines":[863,863],"bytes":216,"LF":1,"sha256_short12":"4085d1d2eb7c"}
  B214:863-890: {"source":"B214","lines":[863,890],"bytes":4493,"LF":28,"sha256_short12":"6b73eac28358"}
  B214:864-864: {"source":"B214","lines":[864,864],"bytes":154,"LF":1,"sha256_short12":"a702fd43ec24"}
  B214:865-865: {"source":"B214","lines":[865,865],"bytes":157,"LF":1,"sha256_short12":"fe637f8e1e85"}
  B214:866-866: {"source":"B214","lines":[866,866],"bytes":139,"LF":1,"sha256_short12":"ddb660b085f2"}
  B214:867-867: {"source":"B214","lines":[867,867],"bytes":122,"LF":1,"sha256_short12":"c5dc0f3bf023"}
  B214:868-868: {"source":"B214","lines":[868,868],"bytes":216,"LF":1,"sha256_short12":"4e4c2f49163e"}
  B214:869-869: {"source":"B214","lines":[869,869],"bytes":154,"LF":1,"sha256_short12":"1dbf6a8eed50"}
  B214:870-870: {"source":"B214","lines":[870,870],"bytes":157,"LF":1,"sha256_short12":"8a4342ca2889"}
  B214:871-871: {"source":"B214","lines":[871,871],"bytes":139,"LF":1,"sha256_short12":"4f330114e38d"}
  B214:872-872: {"source":"B214","lines":[872,872],"bytes":123,"LF":1,"sha256_short12":"c5fe18e872c4"}
  B214:873-873: {"source":"B214","lines":[873,873],"bytes":217,"LF":1,"sha256_short12":"a757db6661df"}
  B214:874-874: {"source":"B214","lines":[874,874],"bytes":157,"LF":1,"sha256_short12":"c16beb92e50b"}
  B214:875-875: {"source":"B214","lines":[875,875],"bytes":159,"LF":1,"sha256_short12":"b526c494e590"}
  B214:876-876: {"source":"B214","lines":[876,876],"bytes":162,"LF":1,"sha256_short12":"e19482080c4d"}
  B214:877-877: {"source":"B214","lines":[877,877],"bytes":175,"LF":1,"sha256_short12":"46ead930fc3a"}
  B214:878-878: {"source":"B214","lines":[878,878],"bytes":123,"LF":1,"sha256_short12":"f608116fcf71"}
  B214:879-879: {"source":"B214","lines":[879,879],"bytes":217,"LF":1,"sha256_short12":"ca6a6fd994d9"}
  B214:880-880: {"source":"B214","lines":[880,880],"bytes":157,"LF":1,"sha256_short12":"912aca32979c"}
  B214:881-881: {"source":"B214","lines":[881,881],"bytes":159,"LF":1,"sha256_short12":"b5a40785aeb3"}
  B214:882-882: {"source":"B214","lines":[882,882],"bytes":162,"LF":1,"sha256_short12":"49df18225730"}
  B214:883-883: {"source":"B214","lines":[883,883],"bytes":175,"LF":1,"sha256_short12":"106271d6e2c5"}
  B214:884-884: {"source":"B214","lines":[884,884],"bytes":123,"LF":1,"sha256_short12":"a23d6a9f31f1"}
  B214:885-885: {"source":"B214","lines":[885,885],"bytes":190,"LF":1,"sha256_short12":"f075fa2b90f1"}
  B214:886-886: {"source":"B214","lines":[886,886],"bytes":160,"LF":1,"sha256_short12":"2ba558096456"}
  B214:887-887: {"source":"B214","lines":[887,887],"bytes":114,"LF":1,"sha256_short12":"8cb7f258a4e5"}
  B214:888-888: {"source":"B214","lines":[888,888],"bytes":190,"LF":1,"sha256_short12":"0ea183a7a6a2"}
  B214:889-889: {"source":"B214","lines":[889,889],"bytes":162,"LF":1,"sha256_short12":"c1011ea0b66b"}
  B214:890-890: {"source":"B214","lines":[890,890],"bytes":114,"LF":1,"sha256_short12":"5646ad644ddf"}
  B214:891-891: {"source":"B214","lines":[891,891],"bytes":218,"LF":1,"sha256_short12":"c2799168cded"}
  B214:892-892: {"source":"B214","lines":[892,892],"bytes":156,"LF":1,"sha256_short12":"a5928077a706"}
  B214:893-893: {"source":"B214","lines":[893,893],"bytes":204,"LF":1,"sha256_short12":"d1592c78f4bd"}
  B214:894-894: {"source":"B214","lines":[894,894],"bytes":156,"LF":1,"sha256_short12":"c0886effab83"}
  B214:895-895: {"source":"B214","lines":[895,895],"bytes":139,"LF":1,"sha256_short12":"8f517efc955a"}
  B214:896-896: {"source":"B214","lines":[896,896],"bytes":156,"LF":1,"sha256_short12":"27e88b64620f"}
  B214:897-897: {"source":"B214","lines":[897,897],"bytes":230,"LF":1,"sha256_short12":"ef4728c4b135"}
  B214:898-898: {"source":"B214","lines":[898,898],"bytes":204,"LF":1,"sha256_short12":"1ea151e6a5ac"}
  B214:899-899: {"source":"B214","lines":[899,899],"bytes":121,"LF":1,"sha256_short12":"d4f5ead9d67a"}
  B214:900-900: {"source":"B214","lines":[900,900],"bytes":217,"LF":1,"sha256_short12":"b21dff2e652d"}
  B214:900-927: {"source":"B214","lines":[900,927],"bytes":4502,"LF":28,"sha256_short12":"605aa04e62cf"}
  B214:901-901: {"source":"B214","lines":[901,901],"bytes":155,"LF":1,"sha256_short12":"1b6020c0ca87"}
  B214:902-902: {"source":"B214","lines":[902,902],"bytes":158,"LF":1,"sha256_short12":"35b21f5a36cc"}
  B214:903-903: {"source":"B214","lines":[903,903],"bytes":140,"LF":1,"sha256_short12":"54372a5d620b"}
  B214:904-904: {"source":"B214","lines":[904,904],"bytes":123,"LF":1,"sha256_short12":"142611aa73e1"}
  B214:905-905: {"source":"B214","lines":[905,905],"bytes":217,"LF":1,"sha256_short12":"7e7cdaab9f32"}
  B214:906-906: {"source":"B214","lines":[906,906],"bytes":155,"LF":1,"sha256_short12":"f31d66aa5ab3"}
  B214:907-907: {"source":"B214","lines":[907,907],"bytes":158,"LF":1,"sha256_short12":"a24e1575f571"}
  B214:908-908: {"source":"B214","lines":[908,908],"bytes":140,"LF":1,"sha256_short12":"191cbe16ecbb"}
  B214:909-909: {"source":"B214","lines":[909,909],"bytes":123,"LF":1,"sha256_short12":"da066f3cb1e2"}
  B214:910-910: {"source":"B214","lines":[910,910],"bytes":217,"LF":1,"sha256_short12":"f4e440e5f1c9"}
  B214:911-911: {"source":"B214","lines":[911,911],"bytes":157,"LF":1,"sha256_short12":"b6032b58412e"}
  B214:912-912: {"source":"B214","lines":[912,912],"bytes":159,"LF":1,"sha256_short12":"3e2d97c5b0f7"}
  B214:913-913: {"source":"B214","lines":[913,913],"bytes":162,"LF":1,"sha256_short12":"e5f0539c9b7d"}
  B214:914-914: {"source":"B214","lines":[914,914],"bytes":175,"LF":1,"sha256_short12":"aa592880f6d9"}
  B214:915-915: {"source":"B214","lines":[915,915],"bytes":123,"LF":1,"sha256_short12":"9bca5a7875b9"}
  B214:916-916: {"source":"B214","lines":[916,916],"bytes":217,"LF":1,"sha256_short12":"5b8af37e61e3"}
  B214:917-917: {"source":"B214","lines":[917,917],"bytes":157,"LF":1,"sha256_short12":"99e13a22d6c3"}
  B214:918-918: {"source":"B214","lines":[918,918],"bytes":159,"LF":1,"sha256_short12":"372174c1eab4"}
  B214:919-919: {"source":"B214","lines":[919,919],"bytes":162,"LF":1,"sha256_short12":"bb861580c38d"}
  B214:920-920: {"source":"B214","lines":[920,920],"bytes":175,"LF":1,"sha256_short12":"461f4c3edf36"}
  B214:921-921: {"source":"B214","lines":[921,921],"bytes":123,"LF":1,"sha256_short12":"2011841f9d9f"}
  B214:922-922: {"source":"B214","lines":[922,922],"bytes":190,"LF":1,"sha256_short12":"01295a35be86"}
  B214:923-923: {"source":"B214","lines":[923,923],"bytes":162,"LF":1,"sha256_short12":"8666b9b032b7"}
  B214:924-924: {"source":"B214","lines":[924,924],"bytes":114,"LF":1,"sha256_short12":"b3d23c60de12"}
  B214:925-925: {"source":"B214","lines":[925,925],"bytes":190,"LF":1,"sha256_short12":"74b56a331a80"}
  B214:926-926: {"source":"B214","lines":[926,926],"bytes":160,"LF":1,"sha256_short12":"e8c52df26ce6"}
  B214:927-927: {"source":"B214","lines":[927,927],"bytes":114,"LF":1,"sha256_short12":"13cc6e7c3f8c"}
  B214:929-929: {"source":"B214","lines":[929,929],"bytes":223,"LF":1,"sha256_short12":"1966466956e0"}
  B214:930-930: {"source":"B214","lines":[930,930],"bytes":163,"LF":1,"sha256_short12":"02abe08444e5"}
  B214:931-931: {"source":"B214","lines":[931,931],"bytes":165,"LF":1,"sha256_short12":"d00eceb140bd"}
  B214:932-932: {"source":"B214","lines":[932,932],"bytes":169,"LF":1,"sha256_short12":"8f3d7793bca9"}
  B214:933-933: {"source":"B214","lines":[933,933],"bytes":181,"LF":1,"sha256_short12":"7e218f5196f7"}
  B214:934-934: {"source":"B214","lines":[934,934],"bytes":128,"LF":1,"sha256_short12":"c7fddcd1ed9e"}
  B214:935-935: {"source":"B214","lines":[935,935],"bytes":223,"LF":1,"sha256_short12":"a2174ff11281"}
  B214:936-936: {"source":"B214","lines":[936,936],"bytes":163,"LF":1,"sha256_short12":"be567379045e"}
  B214:937-937: {"source":"B214","lines":[937,937],"bytes":165,"LF":1,"sha256_short12":"705d40013beb"}
  B214:938-938: {"source":"B214","lines":[938,938],"bytes":170,"LF":1,"sha256_short12":"5fef05fd5ac8"}
  B214:939-939: {"source":"B214","lines":[939,939],"bytes":183,"LF":1,"sha256_short12":"f01c085c3f4f"}
  B214:940-940: {"source":"B214","lines":[940,940],"bytes":130,"LF":1,"sha256_short12":"751c383d32e2"}
  B215:597-597: {"source":"B215","lines":[597,597],"bytes":177,"LF":1,"sha256_short12":"77342780bbab"}
  B215:598-598: {"source":"B215","lines":[598,598],"bytes":126,"LF":1,"sha256_short12":"895339b2c870"}
  B215:599-599: {"source":"B215","lines":[599,599],"bytes":148,"LF":1,"sha256_short12":"37c1e676cc1c"}
  B215:600-600: {"source":"B215","lines":[600,600],"bytes":146,"LF":1,"sha256_short12":"acc2f5eee82d"}
  B215:601-601: {"source":"B215","lines":[601,601],"bytes":1887,"LF":1,"sha256_short12":"486c3ae27c5e"}
  B215:602-602: {"source":"B215","lines":[602,602],"bytes":1889,"LF":1,"sha256_short12":"ccd1997834cc"}
  B215:603-603: {"source":"B215","lines":[603,603],"bytes":1913,"LF":1,"sha256_short12":"30f2d2ae2797"}
  B215:604-604: {"source":"B215","lines":[604,604],"bytes":259,"LF":1,"sha256_short12":"0b46b38857eb"}
  B215:605-605: {"source":"B215","lines":[605,605],"bytes":158,"LF":1,"sha256_short12":"008a613650a1"}
  B215:606-606: {"source":"B215","lines":[606,606],"bytes":158,"LF":1,"sha256_short12":"d300d72a00f8"}
  B215:607-607: {"source":"B215","lines":[607,607],"bytes":157,"LF":1,"sha256_short12":"e40229edf033"}
  B215:608-608: {"source":"B215","lines":[608,608],"bytes":164,"LF":1,"sha256_short12":"33df3a960c6a"}
  B215:609-609: {"source":"B215","lines":[609,609],"bytes":151,"LF":1,"sha256_short12":"f2695fa56ae2"}
  B215:610-610: {"source":"B215","lines":[610,610],"bytes":141,"LF":1,"sha256_short12":"19f865d32316"}
  B215:611-611: {"source":"B215","lines":[611,611],"bytes":156,"LF":1,"sha256_short12":"c75d6e6e757c"}
  B215:612-612: {"source":"B215","lines":[612,612],"bytes":143,"LF":1,"sha256_short12":"eb0e54f8e0c8"}
  B215:613-613: {"source":"B215","lines":[613,613],"bytes":170,"LF":1,"sha256_short12":"ddfe472432d5"}
  B215:614-614: {"source":"B215","lines":[614,614],"bytes":169,"LF":1,"sha256_short12":"68916c96e054"}
  B215:615-615: {"source":"B215","lines":[615,615],"bytes":150,"LF":1,"sha256_short12":"7dcae94c4b7b"}
  B215:616-616: {"source":"B215","lines":[616,616],"bytes":133,"LF":1,"sha256_short12":"8c505aeb01ab"}
  B215:617-617: {"source":"B215","lines":[617,617],"bytes":175,"LF":1,"sha256_short12":"fd435f75775b"}
  B215:654-654: {"source":"B215","lines":[654,654],"bytes":178,"LF":1,"sha256_short12":"8a9e0c5d331f"}
  B215:655-655: {"source":"B215","lines":[655,655],"bytes":126,"LF":1,"sha256_short12":"631ea70ca905"}
  B215:656-656: {"source":"B215","lines":[656,656],"bytes":149,"LF":1,"sha256_short12":"2aa9fa63385d"}
  B215:657-657: {"source":"B215","lines":[657,657],"bytes":146,"LF":1,"sha256_short12":"57740becc512"}
  B215:658-658: {"source":"B215","lines":[658,658],"bytes":1887,"LF":1,"sha256_short12":"13736937eb94"}
  B215:659-659: {"source":"B215","lines":[659,659],"bytes":1898,"LF":1,"sha256_short12":"57dac2f72e4f"}
  B215:660-660: {"source":"B215","lines":[660,660],"bytes":1922,"LF":1,"sha256_short12":"999a6788b9bb"}
  B215:661-661: {"source":"B215","lines":[661,661],"bytes":259,"LF":1,"sha256_short12":"bc2f2bd38724"}
  B215:662-662: {"source":"B215","lines":[662,662],"bytes":158,"LF":1,"sha256_short12":"776e5c7a677f"}
  B215:663-663: {"source":"B215","lines":[663,663],"bytes":158,"LF":1,"sha256_short12":"19d4a28f4a93"}
  B215:664-664: {"source":"B215","lines":[664,664],"bytes":157,"LF":1,"sha256_short12":"6e52d5f77695"}
  B215:665-665: {"source":"B215","lines":[665,665],"bytes":164,"LF":1,"sha256_short12":"3b8b1df5fa76"}
  B215:666-666: {"source":"B215","lines":[666,666],"bytes":151,"LF":1,"sha256_short12":"8878989df693"}
  B215:667-667: {"source":"B215","lines":[667,667],"bytes":141,"LF":1,"sha256_short12":"4a8e4dcdc3a7"}
  B215:668-668: {"source":"B215","lines":[668,668],"bytes":156,"LF":1,"sha256_short12":"af0f2dd2129d"}
  B215:669-669: {"source":"B215","lines":[669,669],"bytes":144,"LF":1,"sha256_short12":"dfbfb4c666bf"}
  B215:670-670: {"source":"B215","lines":[670,670],"bytes":171,"LF":1,"sha256_short12":"3d2c709bb830"}
  B215:671-671: {"source":"B215","lines":[671,671],"bytes":170,"LF":1,"sha256_short12":"61fd80e03367"}
  B215:672-672: {"source":"B215","lines":[672,672],"bytes":149,"LF":1,"sha256_short12":"c6f6aae81f30"}
  B215:673-673: {"source":"B215","lines":[673,673],"bytes":222,"LF":1,"sha256_short12":"08ff873fe16d"}
  B215:674-674: {"source":"B215","lines":[674,674],"bytes":196,"LF":1,"sha256_short12":"ec08afa250c5"}
  B215:675-675: {"source":"B215","lines":[675,675],"bytes":207,"LF":1,"sha256_short12":"b3a6f05018c0"}
  B215:676-676: {"source":"B215","lines":[676,676],"bytes":140,"LF":1,"sha256_short12":"02b9ec127c8c"}
  B215:677-677: {"source":"B215","lines":[677,677],"bytes":164,"LF":1,"sha256_short12":"84ba05ad3716"}
  B215:678-678: {"source":"B215","lines":[678,678],"bytes":188,"LF":1,"sha256_short12":"8889d914da1b"}
  B215:679-679: {"source":"B215","lines":[679,679],"bytes":190,"LF":1,"sha256_short12":"2132a9c769a7"}
  B215:680-680: {"source":"B215","lines":[680,680],"bytes":180,"LF":1,"sha256_short12":"b4da63cf5fb8"}
  B215:681-681: {"source":"B215","lines":[681,681],"bytes":158,"LF":1,"sha256_short12":"9cd395b3b1a7"}
  B215:682-682: {"source":"B215","lines":[682,682],"bytes":255,"LF":1,"sha256_short12":"a0235d23952e"}
  B215:683-683: {"source":"B215","lines":[683,683],"bytes":155,"LF":1,"sha256_short12":"9adcf3339e4e"}
  B215:684-684: {"source":"B215","lines":[684,684],"bytes":137,"LF":1,"sha256_short12":"acba686de6fa"}
  B215:685-685: {"source":"B215","lines":[685,685],"bytes":159,"LF":1,"sha256_short12":"cf5074f7cb3c"}
  B215:686-686: {"source":"B215","lines":[686,686],"bytes":154,"LF":1,"sha256_short12":"3bc4a673b9a5"}
  B215:687-687: {"source":"B215","lines":[687,687],"bytes":167,"LF":1,"sha256_short12":"2f8897629b63"}
  B215:688-688: {"source":"B215","lines":[688,688],"bytes":146,"LF":1,"sha256_short12":"3611a4dbd25e"}
  B215:689-689: {"source":"B215","lines":[689,689],"bytes":175,"LF":1,"sha256_short12":"7e34fc6ca85d"}
  B215:716-716: {"source":"B215","lines":[716,716],"bytes":195,"LF":1,"sha256_short12":"83b6a337d255"}
  B215:717-717: {"source":"B215","lines":[717,717],"bytes":283,"LF":1,"sha256_short12":"c8cbd7b60774"}
  B215:718-718: {"source":"B215","lines":[718,718],"bytes":155,"LF":1,"sha256_short12":"2f18c619c62e"}
  B215:719-719: {"source":"B215","lines":[719,719],"bytes":147,"LF":1,"sha256_short12":"ae6283b864bd"}
  B215:720-720: {"source":"B215","lines":[720,720],"bytes":158,"LF":1,"sha256_short12":"fd45421d7b81"}
  B215:721-721: {"source":"B215","lines":[721,721],"bytes":153,"LF":1,"sha256_short12":"3f1b38563c44"}
  B215:722-722: {"source":"B215","lines":[722,722],"bytes":1887,"LF":1,"sha256_short12":"e318019ee41c"}
  B215:723-723: {"source":"B215","lines":[723,723],"bytes":1936,"LF":1,"sha256_short12":"edf463906147"}
  B215:724-724: {"source":"B215","lines":[724,724],"bytes":1969,"LF":1,"sha256_short12":"11c9093f9fd0"}
  B215:725-725: {"source":"B215","lines":[725,725],"bytes":1993,"LF":1,"sha256_short12":"78b19b3f0653"}
  B215:726-726: {"source":"B215","lines":[726,726],"bytes":259,"LF":1,"sha256_short12":"a91d27c0f403"}
  B215:727-727: {"source":"B215","lines":[727,727],"bytes":158,"LF":1,"sha256_short12":"9ae639d6c8f7"}
  B215:728-728: {"source":"B215","lines":[728,728],"bytes":158,"LF":1,"sha256_short12":"67a707f05b09"}
  B215:729-729: {"source":"B215","lines":[729,729],"bytes":157,"LF":1,"sha256_short12":"82dfb04be601"}
  B215:730-730: {"source":"B215","lines":[730,730],"bytes":164,"LF":1,"sha256_short12":"caea54854105"}
  B215:731-731: {"source":"B215","lines":[731,731],"bytes":151,"LF":1,"sha256_short12":"5d2f5b073f0e"}
  B215:732-732: {"source":"B215","lines":[732,732],"bytes":141,"LF":1,"sha256_short12":"0260de8ebc1c"}
  B215:733-733: {"source":"B215","lines":[733,733],"bytes":156,"LF":1,"sha256_short12":"599b9c5235d3"}
  B215:734-734: {"source":"B215","lines":[734,734],"bytes":153,"LF":1,"sha256_short12":"7d52f67843f9"}
  B215:735-735: {"source":"B215","lines":[735,735],"bytes":180,"LF":1,"sha256_short12":"121e2050bece"}
  B215:736-736: {"source":"B215","lines":[736,736],"bytes":179,"LF":1,"sha256_short12":"b2148e0fcb06"}
  B215:737-737: {"source":"B215","lines":[737,737],"bytes":149,"LF":1,"sha256_short12":"5804d7e5efa1"}
  B215:738-738: {"source":"B215","lines":[738,738],"bytes":222,"LF":1,"sha256_short12":"9815432b6ce4"}
  B215:739-739: {"source":"B215","lines":[739,739],"bytes":196,"LF":1,"sha256_short12":"fa332c3b3007"}
  B215:740-740: {"source":"B215","lines":[740,740],"bytes":207,"LF":1,"sha256_short12":"6a828b11f323"}
  B215:741-741: {"source":"B215","lines":[741,741],"bytes":140,"LF":1,"sha256_short12":"23f20794fe49"}
  B215:742-742: {"source":"B215","lines":[742,742],"bytes":164,"LF":1,"sha256_short12":"e01ef616177a"}
  B215:743-743: {"source":"B215","lines":[743,743],"bytes":188,"LF":1,"sha256_short12":"86fec0377753"}
  B215:744-744: {"source":"B215","lines":[744,744],"bytes":190,"LF":1,"sha256_short12":"2510012872cf"}
  B215:745-745: {"source":"B215","lines":[745,745],"bytes":180,"LF":1,"sha256_short12":"4d9927f9b295"}
  B215:746-746: {"source":"B215","lines":[746,746],"bytes":158,"LF":1,"sha256_short12":"6102acad154e"}
  B215:747-747: {"source":"B215","lines":[747,747],"bytes":255,"LF":1,"sha256_short12":"371d96e54bba"}
  B215:748-748: {"source":"B215","lines":[748,748],"bytes":155,"LF":1,"sha256_short12":"f07d463838ee"}
  B215:749-749: {"source":"B215","lines":[749,749],"bytes":137,"LF":1,"sha256_short12":"eeb68446604f"}
  B215:750-750: {"source":"B215","lines":[750,750],"bytes":159,"LF":1,"sha256_short12":"8701ff89abd2"}
  B215:751-751: {"source":"B215","lines":[751,751],"bytes":154,"LF":1,"sha256_short12":"7d55a3bfe082"}
  B215:752-752: {"source":"B215","lines":[752,752],"bytes":167,"LF":1,"sha256_short12":"347b7e252b9f"}
  B215:753-753: {"source":"B215","lines":[753,753],"bytes":146,"LF":1,"sha256_short12":"dd7df4b587a8"}
  B215:754-754: {"source":"B215","lines":[754,754],"bytes":175,"LF":1,"sha256_short12":"3ec06b43bc55"}
  B215:756-756: {"source":"B215","lines":[756,756],"bytes":185,"LF":1,"sha256_short12":"478d318490d0"}
  B215:757-757: {"source":"B215","lines":[757,757],"bytes":273,"LF":1,"sha256_short12":"cd9d672d23b8"}
  B215:758-758: {"source":"B215","lines":[758,758],"bytes":144,"LF":1,"sha256_short12":"0f0a9707d6b8"}
  B215:759-759: {"source":"B215","lines":[759,759],"bytes":147,"LF":1,"sha256_short12":"1a6b1a18827a"}
  B215:760-760: {"source":"B215","lines":[760,760],"bytes":148,"LF":1,"sha256_short12":"5862acc4b564"}
  B215:761-761: {"source":"B215","lines":[761,761],"bytes":153,"LF":1,"sha256_short12":"7fed8bc2821e"}
  B215:762-762: {"source":"B215","lines":[762,762],"bytes":1887,"LF":1,"sha256_short12":"e7ba6de15214"}
  B215:763-763: {"source":"B215","lines":[763,763],"bytes":1922,"LF":1,"sha256_short12":"44ae6065299d"}
  B215:764-764: {"source":"B215","lines":[764,764],"bytes":1899,"LF":1,"sha256_short12":"cd476fe28be5"}
  B215:765-765: {"source":"B215","lines":[765,765],"bytes":1923,"LF":1,"sha256_short12":"94bc0f97c708"}
  B215:766-766: {"source":"B215","lines":[766,766],"bytes":259,"LF":1,"sha256_short12":"59ba07f30ed9"}
  B215:767-767: {"source":"B215","lines":[767,767],"bytes":158,"LF":1,"sha256_short12":"9e4d9db5979e"}
  B215:768-768: {"source":"B215","lines":[768,768],"bytes":158,"LF":1,"sha256_short12":"2c151a308dc0"}
  B215:769-769: {"source":"B215","lines":[769,769],"bytes":157,"LF":1,"sha256_short12":"f122c81d1b17"}
  B215:770-770: {"source":"B215","lines":[770,770],"bytes":164,"LF":1,"sha256_short12":"ecbf76afe5c7"}
  B215:771-771: {"source":"B215","lines":[771,771],"bytes":151,"LF":1,"sha256_short12":"51eaa868d5b0"}
  B215:772-772: {"source":"B215","lines":[772,772],"bytes":141,"LF":1,"sha256_short12":"aa3eec6b94c7"}
  B215:773-773: {"source":"B215","lines":[773,773],"bytes":156,"LF":1,"sha256_short12":"f1916ad5b756"}
  B215:774-774: {"source":"B215","lines":[774,774],"bytes":143,"LF":1,"sha256_short12":"d49fa3257df4"}
  B215:775-775: {"source":"B215","lines":[775,775],"bytes":170,"LF":1,"sha256_short12":"b3695ceada68"}
  B215:776-776: {"source":"B215","lines":[776,776],"bytes":169,"LF":1,"sha256_short12":"c0bae501cdfd"}
  B215:777-777: {"source":"B215","lines":[777,777],"bytes":149,"LF":1,"sha256_short12":"a8bcfd8efc7c"}
  B215:778-778: {"source":"B215","lines":[778,778],"bytes":222,"LF":1,"sha256_short12":"4b36395a3e87"}
  B215:779-779: {"source":"B215","lines":[779,779],"bytes":196,"LF":1,"sha256_short12":"2cb07904e282"}
  B215:780-780: {"source":"B215","lines":[780,780],"bytes":207,"LF":1,"sha256_short12":"07b144fe3d07"}
  B215:781-781: {"source":"B215","lines":[781,781],"bytes":140,"LF":1,"sha256_short12":"8cc6f7f9ca34"}
  B215:782-782: {"source":"B215","lines":[782,782],"bytes":164,"LF":1,"sha256_short12":"0351d960f609"}
  B215:783-783: {"source":"B215","lines":[783,783],"bytes":188,"LF":1,"sha256_short12":"51de8056bef1"}
  B215:784-784: {"source":"B215","lines":[784,784],"bytes":177,"LF":1,"sha256_short12":"d3d7880daf0a"}
  B215:785-785: {"source":"B215","lines":[785,785],"bytes":167,"LF":1,"sha256_short12":"5cc24e9b125c"}
  B215:786-786: {"source":"B215","lines":[786,786],"bytes":145,"LF":1,"sha256_short12":"65d53c695232"}
  B215:787-787: {"source":"B215","lines":[787,787],"bytes":256,"LF":1,"sha256_short12":"7684f3cd44db"}
  B215:788-788: {"source":"B215","lines":[788,788],"bytes":156,"LF":1,"sha256_short12":"af62fec11a7d"}
  B215:789-789: {"source":"B215","lines":[789,789],"bytes":138,"LF":1,"sha256_short12":"5888ba644f51"}
  B215:790-790: {"source":"B215","lines":[790,790],"bytes":166,"LF":1,"sha256_short12":"229d20a3e62b"}
  B215:791-791: {"source":"B215","lines":[791,791],"bytes":145,"LF":1,"sha256_short12":"ff312b8556de"}
  B215:792-792: {"source":"B215","lines":[792,792],"bytes":175,"LF":1,"sha256_short12":"115f09d72944"}
  B215:836-836: {"source":"B215","lines":[836,836],"bytes":30,"LF":1,"sha256_short12":"e586e608fe7d"}
  B215:838-838: {"source":"B215","lines":[838,838],"bytes":393,"LF":1,"sha256_short12":"5df6ecebdafa"}
  B215:840-840: {"source":"B215","lines":[840,840],"bytes":393,"LF":1,"sha256_short12":"33a43cc3b2a7"}
  B215:842-842: {"source":"B215","lines":[842,842],"bytes":393,"LF":1,"sha256_short12":"4a5c5383366f"}
  B215:843-843: {"source":"B215","lines":[843,843],"bytes":393,"LF":1,"sha256_short12":"a0b723afaf67"}
  B215:846-846: {"source":"B215","lines":[846,846],"bytes":34,"LF":1,"sha256_short12":"eb6a5fa48c68"}
  B215:848-848: {"source":"B215","lines":[848,848],"bytes":524,"LF":1,"sha256_short12":"2cb2572b84de"}
  B215:850-850: {"source":"B215","lines":[850,850],"bytes":526,"LF":1,"sha256_short12":"582f2f2b8622"}
  B215:852-852: {"source":"B215","lines":[852,852],"bytes":544,"LF":1,"sha256_short12":"60139596921a"}
  B215:853-853: {"source":"B215","lines":[853,853],"bytes":524,"LF":1,"sha256_short12":"681e02fe76db"}
  B215:856-856: {"source":"B215","lines":[856,856],"bytes":33,"LF":1,"sha256_short12":"1098af450bf5"}
  B215:858-858: {"source":"B215","lines":[858,858],"bytes":407,"LF":1,"sha256_short12":"61108862ed85"}
  B215:860-860: {"source":"B215","lines":[860,860],"bytes":281,"LF":1,"sha256_short12":"7bbcdf72e4b0"}
  B215:862-862: {"source":"B215","lines":[862,862],"bytes":281,"LF":1,"sha256_short12":"b19fd440a287"}
  B215:863-863: {"source":"B215","lines":[863,863],"bytes":281,"LF":1,"sha256_short12":"3d3e47010fd0"}
  B215:866-866: {"source":"B215","lines":[866,866],"bytes":35,"LF":1,"sha256_short12":"b88360db1cab"}
  B215:868-868: {"source":"B215","lines":[868,868],"bytes":283,"LF":1,"sha256_short12":"752dad175f86"}
  B215:870-870: {"source":"B215","lines":[870,870],"bytes":543,"LF":1,"sha256_short12":"9519447b9d3b"}
  B215:872-872: {"source":"B215","lines":[872,872],"bytes":543,"LF":1,"sha256_short12":"56b8b5d08694"}
  B215:873-873: {"source":"B215","lines":[873,873],"bytes":530,"LF":1,"sha256_short12":"31326e6020c4"}
  B215:876-876: {"source":"B215","lines":[876,876],"bytes":35,"LF":1,"sha256_short12":"645f3f906c06"}
  B215:878-878: {"source":"B215","lines":[878,878],"bytes":292,"LF":1,"sha256_short12":"3ccc4516495f"}
  B215:880-880: {"source":"B215","lines":[880,880],"bytes":277,"LF":1,"sha256_short12":"eb40783111d4"}
  B215:882-882: {"source":"B215","lines":[882,882],"bytes":277,"LF":1,"sha256_short12":"55d5d7b54616"}
  B215:883-883: {"source":"B215","lines":[883,883],"bytes":504,"LF":1,"sha256_short12":"5dd7f521f20a"}
  B215:886-886: {"source":"B215","lines":[886,886],"bytes":38,"LF":1,"sha256_short12":"dbae7b8ce78f"}
  B215:888-888: {"source":"B215","lines":[888,888],"bytes":294,"LF":1,"sha256_short12":"f2441beca10d"}
  B215:890-890: {"source":"B215","lines":[890,890],"bytes":613,"LF":1,"sha256_short12":"3bc7939aaaae"}
  B215:892-892: {"source":"B215","lines":[892,892],"bytes":613,"LF":1,"sha256_short12":"77f428cb3e8d"}
  B215:893-893: {"source":"B215","lines":[893,893],"bytes":279,"LF":1,"sha256_short12":"dee3e27648ce"}
  B215:896-896: {"source":"B215","lines":[896,896],"bytes":33,"LF":1,"sha256_short12":"a6b056ddcd39"}
  B215:898-898: {"source":"B215","lines":[898,898],"bytes":283,"LF":1,"sha256_short12":"4f32c8b4e200"}
  B215:900-900: {"source":"B215","lines":[900,900],"bytes":283,"LF":1,"sha256_short12":"7a67589c5633"}
  B215:902-902: {"source":"B215","lines":[902,902],"bytes":283,"LF":1,"sha256_short12":"6d6c5b9d8421"}
  B215:903-903: {"source":"B215","lines":[903,903],"bytes":501,"LF":1,"sha256_short12":"545328b1817c"}
  B215:906-906: {"source":"B215","lines":[906,906],"bytes":36,"LF":1,"sha256_short12":"95b3ef3ca9b8"}
  B215:908-908: {"source":"B215","lines":[908,908],"bytes":286,"LF":1,"sha256_short12":"3dc6d090d5df"}
  B215:910-910: {"source":"B215","lines":[910,910],"bytes":505,"LF":1,"sha256_short12":"3e1c494e7a55"}
  B215:912-912: {"source":"B215","lines":[912,912],"bytes":505,"LF":1,"sha256_short12":"238a190d9eb8"}
  B215:913-913: {"source":"B215","lines":[913,913],"bytes":286,"LF":1,"sha256_short12":"5b68144a575e"}
  B215:916-916: {"source":"B215","lines":[916,916],"bytes":177,"LF":1,"sha256_short12":"474ce204edfd"}
  B215:917-917: {"source":"B215","lines":[917,917],"bytes":126,"LF":1,"sha256_short12":"94cc237717f3"}
  B215:918-918: {"source":"B215","lines":[918,918],"bytes":148,"LF":1,"sha256_short12":"04e2732299b9"}
  B215:919-919: {"source":"B215","lines":[919,919],"bytes":146,"LF":1,"sha256_short12":"ef052e76e1d9"}
  B215:920-920: {"source":"B215","lines":[920,920],"bytes":184,"LF":1,"sha256_short12":"267836371c6d"}
  B215:921-921: {"source":"B215","lines":[921,921],"bytes":273,"LF":1,"sha256_short12":"534c125cf38f"}
  B215:922-922: {"source":"B215","lines":[922,922],"bytes":144,"LF":1,"sha256_short12":"86726f71b67d"}
  B215:923-923: {"source":"B215","lines":[923,923],"bytes":147,"LF":1,"sha256_short12":"c744f25bcb73"}
  B215:924-924: {"source":"B215","lines":[924,924],"bytes":147,"LF":1,"sha256_short12":"b93a7e9a08f1"}
  B215:925-925: {"source":"B215","lines":[925,925],"bytes":154,"LF":1,"sha256_short12":"703587a93282"}
  B215:926-926: {"source":"B215","lines":[926,926],"bytes":186,"LF":1,"sha256_short12":"61cd47680808"}
  B215:927-927: {"source":"B215","lines":[927,927],"bytes":275,"LF":1,"sha256_short12":"5ee1e9fb1c50"}
  B215:928-928: {"source":"B215","lines":[928,928],"bytes":147,"LF":1,"sha256_short12":"b1c007b061cf"}
  B215:929-929: {"source":"B215","lines":[929,929],"bytes":148,"LF":1,"sha256_short12":"de0a8b908a66"}
  B215:930-930: {"source":"B215","lines":[930,930],"bytes":149,"LF":1,"sha256_short12":"db896d26a3c6"}
  B215:931-931: {"source":"B215","lines":[931,931],"bytes":154,"LF":1,"sha256_short12":"e9113e609780"}
  B215:932-932: {"source":"B215","lines":[932,932],"bytes":178,"LF":1,"sha256_short12":"9bf7f5bbabb8"}
  B215:933-933: {"source":"B215","lines":[933,933],"bytes":127,"LF":1,"sha256_short12":"59b6c3816e71"}
  B215:934-934: {"source":"B215","lines":[934,934],"bytes":149,"LF":1,"sha256_short12":"7110234fef8c"}
  B215:935-935: {"source":"B215","lines":[935,935],"bytes":147,"LF":1,"sha256_short12":"6bec559b8637"}
  B215:936-936: {"source":"B215","lines":[936,936],"bytes":1887,"LF":1,"sha256_short12":"b37f97370212"}
  B215:937-937: {"source":"B215","lines":[937,937],"bytes":1889,"LF":1,"sha256_short12":"fd707749a72d"}
  B215:938-938: {"source":"B215","lines":[938,938],"bytes":1919,"LF":1,"sha256_short12":"f5128dbe2a92"}
  B215:939-939: {"source":"B215","lines":[939,939],"bytes":1893,"LF":1,"sha256_short12":"171388d89736"}
  B215:940-940: {"source":"B215","lines":[940,940],"bytes":1919,"LF":1,"sha256_short12":"3eeb3927e7cd"}
  B215:941-941: {"source":"B215","lines":[941,941],"bytes":1896,"LF":1,"sha256_short12":"98b4cd3285aa"}
  B215:942-942: {"source":"B215","lines":[942,942],"bytes":1896,"LF":1,"sha256_short12":"c44acaec4646"}
  B215:946-946: {"source":"B215","lines":[946,946],"bytes":204,"LF":1,"sha256_short12":"198371e83e33"}
  B215:948-948: {"source":"B215","lines":[948,948],"bytes":189,"LF":1,"sha256_short12":"93ac2ca089f7"}
  B215:949-949: {"source":"B215","lines":[949,949],"bytes":122,"LF":1,"sha256_short12":"af5ed76a954d"}
  B215:953-953: {"source":"B215","lines":[953,953],"bytes":162,"LF":1,"sha256_short12":"ac386c63efff"}
  B215:954-954: {"source":"B215","lines":[954,954],"bytes":140,"LF":1,"sha256_short12":"319d72e5bd7e"}
  B215:955-955: {"source":"B215","lines":[955,955],"bytes":238,"LF":1,"sha256_short12":"d43efba91e40"}
  B215:957-957: {"source":"B215","lines":[957,957],"bytes":120,"LF":1,"sha256_short12":"0b801d547181"}
  B215:958-958: {"source":"B215","lines":[958,958],"bytes":142,"LF":1,"sha256_short12":"bb4ee0138cc2"}
  B215:962-962: {"source":"B215","lines":[962,962],"bytes":1898,"LF":1,"sha256_short12":"7d363e26e65f"}
  D215:4845-4845: {"source":"D215","lines":[4845,4845],"bytes":2600,"LF":1,"sha256_short12":"9815431f1489"}
  D215:4846-4846: {"source":"D215","lines":[4846,4846],"bytes":2604,"LF":1,"sha256_short12":"cbb005cd2d5f"}
  D215:4847-4847: {"source":"D215","lines":[4847,4847],"bytes":2608,"LF":1,"sha256_short12":"2d734e4896e9"}
  D215:4848-4848: {"source":"D215","lines":[4848,4848],"bytes":2600,"LF":1,"sha256_short12":"35c0b838e21f"}
  D215:4849-4849: {"source":"D215","lines":[4849,4849],"bytes":2601,"LF":1,"sha256_short12":"b1c7486229d7"}
  D215:4850-4850: {"source":"D215","lines":[4850,4850],"bytes":2600,"LF":1,"sha256_short12":"63428aa5fbd4"}
  D215:4851-4851: {"source":"D215","lines":[4851,4851],"bytes":2600,"LF":1,"sha256_short12":"79ee565c8220"}
  D215:4852-4852: {"source":"D215","lines":[4852,4852],"bytes":2591,"LF":1,"sha256_short12":"303d0deb7b13"}
  D215:4853-4853: {"source":"D215","lines":[4853,4853],"bytes":5562,"LF":1,"sha256_short12":"b20b7efb8159"}
  D215:4854-4854: {"source":"D215","lines":[4854,4854],"bytes":2930,"LF":1,"sha256_short12":"94834562b4b3"}
  D215:4855-4855: {"source":"D215","lines":[4855,4855],"bytes":2946,"LF":1,"sha256_short12":"d0539be6dfdf"}
  D215:4856-4856: {"source":"D215","lines":[4856,4856],"bytes":3214,"LF":1,"sha256_short12":"fe513efbbdbd"}
  D215:4857-4857: {"source":"D215","lines":[4857,4857],"bytes":3547,"LF":1,"sha256_short12":"a3b6c004e7b2"}
  D215:4858-4858: {"source":"D215","lines":[4858,4858],"bytes":2870,"LF":1,"sha256_short12":"d0cc20734bfa"}
  D215:4859-4859: {"source":"D215","lines":[4859,4859],"bytes":6439,"LF":1,"sha256_short12":"169d838221b4"}
  D215:4860-4860: {"source":"D215","lines":[4860,4860],"bytes":6321,"LF":1,"sha256_short12":"9cee5d3e434b"}
  D215:4861-4861: {"source":"D215","lines":[4861,4861],"bytes":7259,"LF":1,"sha256_short12":"6ab4b99e11e3"}
  D215:4862-4862: {"source":"D215","lines":[4862,4862],"bytes":8187,"LF":1,"sha256_short12":"3c3db9fc5289"}
  D215:4863-4863: {"source":"D215","lines":[4863,4863],"bytes":7246,"LF":1,"sha256_short12":"3b8cf68cc349"}
  D215:4864-4864: {"source":"D215","lines":[4864,4864],"bytes":8174,"LF":1,"sha256_short12":"2c594851381b"}
  D215:4865-4865: {"source":"D215","lines":[4865,4865],"bytes":4482,"LF":1,"sha256_short12":"5eca6bd27323"}
  D215:4866-4866: {"source":"D215","lines":[4866,4866],"bytes":4800,"LF":1,"sha256_short12":"87002176957d"}
  D215:4867-4867: {"source":"D215","lines":[4867,4867],"bytes":5132,"LF":1,"sha256_short12":"6c8a31d7c8f2"}
  D215:4868-4868: {"source":"D215","lines":[4868,4868],"bytes":5393,"LF":1,"sha256_short12":"7e48349ca66b"}
  D215:4869-4869: {"source":"D215","lines":[4869,4869],"bytes":5408,"LF":1,"sha256_short12":"ae7b63cd0254"}
  D215:4870-4870: {"source":"D215","lines":[4870,4870],"bytes":5416,"LF":1,"sha256_short12":"32eb18d56b33"}
  D215:4871-4871: {"source":"D215","lines":[4871,4871],"bytes":4490,"LF":1,"sha256_short12":"d45e7f190baa"}
  D215:4872-4872: {"source":"D215","lines":[4872,4872],"bytes":4015,"LF":1,"sha256_short12":"e958332a1e12"}
  D215:4873-4873: {"source":"D215","lines":[4873,4873],"bytes":2976,"LF":1,"sha256_short12":"230885a7ea45"}
  D215:4874-4874: {"source":"D215","lines":[4874,4874],"bytes":2992,"LF":1,"sha256_short12":"2d237b42ea3b"}
  D215:4875-4875: {"source":"D215","lines":[4875,4875],"bytes":2976,"LF":1,"sha256_short12":"3905751d6bb7"}
  D215:4876-4876: {"source":"D215","lines":[4876,4876],"bytes":2990,"LF":1,"sha256_short12":"46ccff708d25"}
  D215:4877-4877: {"source":"D215","lines":[4877,4877],"bytes":2982,"LF":1,"sha256_short12":"16e128dc8f98"}
  D215:4878-4878: {"source":"D215","lines":[4878,4878],"bytes":3743,"LF":1,"sha256_short12":"7566a8e5eaf1"}
  D215:4879-4879: {"source":"D215","lines":[4879,4879],"bytes":2784,"LF":1,"sha256_short12":"613124767c44"}
  D215:4880-4880: {"source":"D215","lines":[4880,4880],"bytes":3231,"LF":1,"sha256_short12":"0065ad8e51eb"}
  D215:4881-4881: {"source":"D215","lines":[4881,4881],"bytes":3286,"LF":1,"sha256_short12":"e3adcfa14cf7"}
  D215:4883-4883: {"source":"D215","lines":[4883,4883],"bytes":4559,"LF":1,"sha256_short12":"e2288323729b"}
  D215:4884-4884: {"source":"D215","lines":[4884,4884],"bytes":4561,"LF":1,"sha256_short12":"ced27419da9e"}
  D215:4885-4885: {"source":"D215","lines":[4885,4885],"bytes":5301,"LF":1,"sha256_short12":"aee5275fce85"}
  D215:4886-4886: {"source":"D215","lines":[4886,4886],"bytes":5301,"LF":1,"sha256_short12":"cef5e47455e5"}
  D215:4887-4887: {"source":"D215","lines":[4887,4887],"bytes":2790,"LF":1,"sha256_short12":"12a4717fb450"}
  D215:4888-4888: {"source":"D215","lines":[4888,4888],"bytes":2800,"LF":1,"sha256_short12":"441aee00142e"}
  D215:4889-4889: {"source":"D215","lines":[4889,4889],"bytes":9918,"LF":1,"sha256_short12":"da2b46adb7f5"}
  D215:4890-4890: {"source":"D215","lines":[4890,4890],"bytes":4575,"LF":1,"sha256_short12":"5d77eb2d9af1"}
  D215:4891-4891: {"source":"D215","lines":[4891,4891],"bytes":4575,"LF":1,"sha256_short12":"4a88b230067f"}
  D215:4892-4892: {"source":"D215","lines":[4892,4892],"bytes":5301,"LF":1,"sha256_short12":"00491fb79e30"}
  D215:4893-4893: {"source":"D215","lines":[4893,4893],"bytes":5301,"LF":1,"sha256_short12":"9f22edadbbdd"}
  D215:4894-4894: {"source":"D215","lines":[4894,4894],"bytes":2800,"LF":1,"sha256_short12":"f1fe37a4e296"}
  D215:4895-4895: {"source":"D215","lines":[4895,4895],"bytes":2790,"LF":1,"sha256_short12":"4044a8b38cef"}
  D215:4896-4896: {"source":"D215","lines":[4896,4896],"bytes":5298,"LF":1,"sha256_short12":"5c094142a4ff"}
  D215:4897-4897: {"source":"D215","lines":[4897,4897],"bytes":5316,"LF":1,"sha256_short12":"1171dfd2761a"}
  D215:4917-4917: {"source":"D215","lines":[4917,4917],"bytes":868,"LF":1,"sha256_short12":"694ff0864d25"}
  D215:4919-4919: {"source":"D215","lines":[4919,4919],"bytes":5340,"LF":1,"sha256_short12":"471036f70b47"}
  D215:4920-4920: {"source":"D215","lines":[4920,4920],"bytes":6823,"LF":1,"sha256_short12":"5b661da81a7c"}
  D215:4921-4921: {"source":"D215","lines":[4921,4921],"bytes":7172,"LF":1,"sha256_short12":"ed6ed2430e0f"}
  D215:4922-4922: {"source":"D215","lines":[4922,4922],"bytes":6898,"LF":1,"sha256_short12":"0d223c88ead1"}
  D215:4923-4923: {"source":"D215","lines":[4923,4923],"bytes":4689,"LF":1,"sha256_short12":"210d7bd231a1"}
  D215:4924-4924: {"source":"D215","lines":[4924,4924],"bytes":3840,"LF":1,"sha256_short12":"174115ebe2ca"}
  D215:4925-4925: {"source":"D215","lines":[4925,4925],"bytes":5340,"LF":1,"sha256_short12":"252ef7a64f6f"}
  D215:4926-4926: {"source":"D215","lines":[4926,4926],"bytes":6823,"LF":1,"sha256_short12":"d7156c22c985"}
  D215:4927-4927: {"source":"D215","lines":[4927,4927],"bytes":7172,"LF":1,"sha256_short12":"739c2e37aa3f"}
  D215:4928-4928: {"source":"D215","lines":[4928,4928],"bytes":6898,"LF":1,"sha256_short12":"92dea8f51033"}
  D215:4929-4929: {"source":"D215","lines":[4929,4929],"bytes":4689,"LF":1,"sha256_short12":"749a9940df4e"}
  D215:4930-4930: {"source":"D215","lines":[4930,4930],"bytes":3840,"LF":1,"sha256_short12":"144718435f93"}
  E215:4106-4106: {"source":"E215","lines":[4106,4106],"bytes":1355,"LF":1,"sha256_short12":"318088a0a7df"}
  E215:4107-4107: {"source":"E215","lines":[4107,4107],"bytes":1359,"LF":1,"sha256_short12":"b4091357517d"}
  E215:4108-4108: {"source":"E215","lines":[4108,4108],"bytes":1363,"LF":1,"sha256_short12":"f7aa1cb2d893"}
  E215:4109-4109: {"source":"E215","lines":[4109,4109],"bytes":1355,"LF":1,"sha256_short12":"704e1d1af219"}
  E215:4110-4110: {"source":"E215","lines":[4110,4110],"bytes":1356,"LF":1,"sha256_short12":"ac42911c6748"}
  E215:4111-4111: {"source":"E215","lines":[4111,4111],"bytes":1355,"LF":1,"sha256_short12":"8d17f6e31708"}
  E215:4112-4112: {"source":"E215","lines":[4112,4112],"bytes":1355,"LF":1,"sha256_short12":"18eae8d91123"}
  E215:4113-4113: {"source":"E215","lines":[4113,4113],"bytes":1348,"LF":1,"sha256_short12":"2c95106ed826"}
  E215:4114-4114: {"source":"E215","lines":[4114,4114],"bytes":4235,"LF":1,"sha256_short12":"e0ade316ad06"}
  E215:4115-4115: {"source":"E215","lines":[4115,4115],"bytes":1672,"LF":1,"sha256_short12":"10b4d5c1ede2"}
  E215:4116-4116: {"source":"E215","lines":[4116,4116],"bytes":1688,"LF":1,"sha256_short12":"965940618814"}
  E215:4117-4117: {"source":"E215","lines":[4117,4117],"bytes":1920,"LF":1,"sha256_short12":"183d04cd4927"}
  E215:4118-4118: {"source":"E215","lines":[4118,4118],"bytes":2217,"LF":1,"sha256_short12":"fabd5b8be513"}
  E215:4119-4119: {"source":"E215","lines":[4119,4119],"bytes":1632,"LF":1,"sha256_short12":"e4b95daba11c"}
  E215:4120-4120: {"source":"E215","lines":[4120,4120],"bytes":5127,"LF":1,"sha256_short12":"4fcce29c5171"}
  E215:4121-4121: {"source":"E215","lines":[4121,4121],"bytes":5009,"LF":1,"sha256_short12":"c1984b788acb"}
  E215:4122-4122: {"source":"E215","lines":[4122,4122],"bytes":5946,"LF":1,"sha256_short12":"eaeb4779ba4f"}
  E215:4123-4123: {"source":"E215","lines":[4123,4123],"bytes":6874,"LF":1,"sha256_short12":"66459f762dfb"}
  E215:4124-4124: {"source":"E215","lines":[4124,4124],"bytes":5933,"LF":1,"sha256_short12":"916fd9ec4f8f"}
  E215:4125-4125: {"source":"E215","lines":[4125,4125],"bytes":6861,"LF":1,"sha256_short12":"b95aab3009a5"}
  E215:4126-4126: {"source":"E215","lines":[4126,4126],"bytes":4915,"LF":1,"sha256_short12":"6a87371093d9"}
  E215:4127-4127: {"source":"E215","lines":[4127,4127],"bytes":5232,"LF":1,"sha256_short12":"1056c53351d7"}
  E215:4128-4128: {"source":"E215","lines":[4128,4128],"bytes":5564,"LF":1,"sha256_short12":"40499709c281"}
  E215:4129-4129: {"source":"E215","lines":[4129,4129],"bytes":5810,"LF":1,"sha256_short12":"ea718d867901"}
  E215:4130-4130: {"source":"E215","lines":[4130,4130],"bytes":5824,"LF":1,"sha256_short12":"eece43080e20"}
  E215:4131-4131: {"source":"E215","lines":[4131,4131],"bytes":5815,"LF":1,"sha256_short12":"dcaf053e89de"}
  E215:4132-4132: {"source":"E215","lines":[4132,4132],"bytes":4922,"LF":1,"sha256_short12":"38c7b0a225b3"}
  E215:4133-4133: {"source":"E215","lines":[4133,4133],"bytes":4428,"LF":1,"sha256_short12":"f429cd977823"}
  E215:4134-4134: {"source":"E215","lines":[4134,4134],"bytes":1712,"LF":1,"sha256_short12":"36fe023f6564"}
  E215:4135-4135: {"source":"E215","lines":[4135,4135],"bytes":1728,"LF":1,"sha256_short12":"0b92e5ab0455"}
  E215:4136-4136: {"source":"E215","lines":[4136,4136],"bytes":1712,"LF":1,"sha256_short12":"e6f86e1caf58"}
  E215:4137-4137: {"source":"E215","lines":[4137,4137],"bytes":1726,"LF":1,"sha256_short12":"7af54f3d524a"}
  E215:4138-4138: {"source":"E215","lines":[4138,4138],"bytes":1718,"LF":1,"sha256_short12":"0f352be26a1a"}
  E215:4139-4139: {"source":"E215","lines":[4139,4139],"bytes":2476,"LF":1,"sha256_short12":"f0764805f0cb"}
  E215:4140-4140: {"source":"E215","lines":[4140,4140],"bytes":1519,"LF":1,"sha256_short12":"b8cbf24dba9a"}
  E215:4141-4141: {"source":"E215","lines":[4141,4141],"bytes":1937,"LF":1,"sha256_short12":"8336070a3e39"}
  E215:4142-4142: {"source":"E215","lines":[4142,4142],"bytes":1980,"LF":1,"sha256_short12":"2e13a675f00b"}
  E215:4150-4150: {"source":"E215","lines":[4150,4150],"bytes":4571,"LF":1,"sha256_short12":"16b209ab3c0d"}
  E215:4151-4151: {"source":"E215","lines":[4151,4151],"bytes":4573,"LF":1,"sha256_short12":"a2c594a645b5"}
  E215:4152-4152: {"source":"E215","lines":[4152,4152],"bytes":5313,"LF":1,"sha256_short12":"2a462e4976cf"}
  E215:4153-4153: {"source":"E215","lines":[4153,4153],"bytes":5313,"LF":1,"sha256_short12":"ee1e0b1215f8"}
  E215:4154-4154: {"source":"E215","lines":[4154,4154],"bytes":2802,"LF":1,"sha256_short12":"9ef27d9ba59a"}
  E215:4155-4155: {"source":"E215","lines":[4155,4155],"bytes":2812,"LF":1,"sha256_short12":"f9b52f807aa0"}
  E215:4156-4156: {"source":"E215","lines":[4156,4156],"bytes":9930,"LF":1,"sha256_short12":"0279329e7cd1"}
  E215:4157-4157: {"source":"E215","lines":[4157,4157],"bytes":4587,"LF":1,"sha256_short12":"087795ea9e7a"}
  E215:4158-4158: {"source":"E215","lines":[4158,4158],"bytes":4587,"LF":1,"sha256_short12":"5ab810e113be"}
  E215:4159-4159: {"source":"E215","lines":[4159,4159],"bytes":5313,"LF":1,"sha256_short12":"0d7d1b920275"}
  E215:4160-4160: {"source":"E215","lines":[4160,4160],"bytes":5313,"LF":1,"sha256_short12":"202926d76dab"}
  E215:4161-4161: {"source":"E215","lines":[4161,4161],"bytes":2812,"LF":1,"sha256_short12":"498d2c24fa4e"}
  E215:4162-4162: {"source":"E215","lines":[4162,4162],"bytes":2802,"LF":1,"sha256_short12":"4427d903fda8"}
  E215:4163-4163: {"source":"E215","lines":[4163,4163],"bytes":5310,"LF":1,"sha256_short12":"a8f1d078ed0d"}
  E215:4164-4164: {"source":"E215","lines":[4164,4164],"bytes":5328,"LF":1,"sha256_short12":"44ed3696bdd4"}
  HL:119-121: {"source":"HL","lines":[119,121],"bytes":81,"LF":3,"sha256_short12":"010cecddd725"}
  HL:265-267: {"source":"HL","lines":[265,267],"bytes":115,"LF":3,"sha256_short12":"c65131ab51e8"}
  HL:277-284: {"source":"HL","lines":[277,284],"bytes":196,"LF":8,"sha256_short12":"b8991ca53f34"}
  I215:142-142: {"source":"I215","lines":[142,142],"bytes":97,"LF":1,"sha256_short12":"ddd6eb63d0ea"}
  I215:143-143: {"source":"I215","lines":[143,143],"bytes":97,"LF":1,"sha256_short12":"6ab9d8938f50"}
  I215:144-144: {"source":"I215","lines":[144,144],"bytes":97,"LF":1,"sha256_short12":"4065c4aaa407"}
  I215:145-145: {"source":"I215","lines":[145,145],"bytes":97,"LF":1,"sha256_short12":"1a3ed526cd14"}
  I215:146-146: {"source":"I215","lines":[146,146],"bytes":97,"LF":1,"sha256_short12":"8545d73f9442"}
  I215:147-147: {"source":"I215","lines":[147,147],"bytes":97,"LF":1,"sha256_short12":"86a3d242d4f3"}
  I215:148-148: {"source":"I215","lines":[148,148],"bytes":97,"LF":1,"sha256_short12":"6f88008dda95"}
  I215:149-149: {"source":"I215","lines":[149,149],"bytes":97,"LF":1,"sha256_short12":"169b7dd0445d"}
  I215:150-150: {"source":"I215","lines":[150,150],"bytes":96,"LF":1,"sha256_short12":"41927865c316"}
  I215:151-151: {"source":"I215","lines":[151,151],"bytes":98,"LF":1,"sha256_short12":"fbb175d284e4"}
  I215:152-152: {"source":"I215","lines":[152,152],"bytes":98,"LF":1,"sha256_short12":"d92da1b19085"}
  I215:153-153: {"source":"I215","lines":[153,153],"bytes":98,"LF":1,"sha256_short12":"7282a6c95976"}
  I215:154-154: {"source":"I215","lines":[154,154],"bytes":98,"LF":1,"sha256_short12":"5aa643a188f6"}
  I215:155-155: {"source":"I215","lines":[155,155],"bytes":97,"LF":1,"sha256_short12":"3ff66d5d6752"}
  I215:156-156: {"source":"I215","lines":[156,156],"bytes":97,"LF":1,"sha256_short12":"c0f607df6ca1"}
  I215:157-157: {"source":"I215","lines":[157,157],"bytes":97,"LF":1,"sha256_short12":"14d34c95b371"}
  I215:158-158: {"source":"I215","lines":[158,158],"bytes":97,"LF":1,"sha256_short12":"5e106508a17d"}
  I215:159-159: {"source":"I215","lines":[159,159],"bytes":97,"LF":1,"sha256_short12":"2402f0cb06e0"}
  I215:160-160: {"source":"I215","lines":[160,160],"bytes":97,"LF":1,"sha256_short12":"3a942c585bb9"}
  I215:161-161: {"source":"I215","lines":[161,161],"bytes":97,"LF":1,"sha256_short12":"52d876238483"}
  I215:162-162: {"source":"I215","lines":[162,162],"bytes":98,"LF":1,"sha256_short12":"c2033ab6c020"}
  I215:163-163: {"source":"I215","lines":[163,163],"bytes":98,"LF":1,"sha256_short12":"6ea5667dc6ca"}
  I215:164-164: {"source":"I215","lines":[164,164],"bytes":98,"LF":1,"sha256_short12":"fec371639761"}
  I215:165-165: {"source":"I215","lines":[165,165],"bytes":98,"LF":1,"sha256_short12":"53ef0803bb66"}
  I215:166-166: {"source":"I215","lines":[166,166],"bytes":98,"LF":1,"sha256_short12":"c095e217274f"}
  I215:167-167: {"source":"I215","lines":[167,167],"bytes":98,"LF":1,"sha256_short12":"c96ddccf18eb"}
  I215:168-168: {"source":"I215","lines":[168,168],"bytes":98,"LF":1,"sha256_short12":"902821484d95"}
  I215:169-169: {"source":"I215","lines":[169,169],"bytes":98,"LF":1,"sha256_short12":"c4856363f799"}
  I215:170-170: {"source":"I215","lines":[170,170],"bytes":98,"LF":1,"sha256_short12":"f421d2b1e44b"}
  I215:171-171: {"source":"I215","lines":[171,171],"bytes":98,"LF":1,"sha256_short12":"22e3382dd71c"}
  I215:172-172: {"source":"I215","lines":[172,172],"bytes":98,"LF":1,"sha256_short12":"d0c8b2a476e2"}
  I215:173-173: {"source":"I215","lines":[173,173],"bytes":98,"LF":1,"sha256_short12":"46f33d764110"}
  I215:174-174: {"source":"I215","lines":[174,174],"bytes":98,"LF":1,"sha256_short12":"46b1642f2af1"}
  I215:175-175: {"source":"I215","lines":[175,175],"bytes":98,"LF":1,"sha256_short12":"15385d6e5831"}
  I215:176-176: {"source":"I215","lines":[176,176],"bytes":98,"LF":1,"sha256_short12":"92b147e81c13"}
  I215:177-177: {"source":"I215","lines":[177,177],"bytes":98,"LF":1,"sha256_short12":"e2ee1e3657de"}
  I215:178-178: {"source":"I215","lines":[178,178],"bytes":98,"LF":1,"sha256_short12":"fdfeb5d19ec0"}
  M213:136-136: {"source":"M213","lines":[136,136],"bytes":586,"LF":1,"sha256_short12":"48c43a2f5538"}
  M213:207-207: {"source":"M213","lines":[207,207],"bytes":224,"LF":1,"sha256_short12":"ddf1d6dd8574"}
  T213:412-412: {"source":"T213","lines":[412,412],"bytes":825,"LF":1,"sha256_short12":"066609614855"}
  T213:419-419: {"source":"T213","lines":[419,419],"bytes":526,"LF":1,"sha256_short12":"55f260879b77"}
  T213:420-420: {"source":"T213","lines":[420,420],"bytes":249,"LF":1,"sha256_short12":"121f7b973959"}
  T213:421-421: {"source":"T213","lines":[421,421],"bytes":249,"LF":1,"sha256_short12":"37722cef440b"}
  T213:422-422: {"source":"T213","lines":[422,422],"bytes":249,"LF":1,"sha256_short12":"32a3374d80fc"}
  T213:423-423: {"source":"T213","lines":[423,423],"bytes":249,"LF":1,"sha256_short12":"c2a50897976e"}
  T213:425-425: {"source":"T213","lines":[425,425],"bytes":301,"LF":1,"sha256_short12":"28848c022081"}
  T213:427-427: {"source":"T213","lines":[427,427],"bytes":658,"LF":1,"sha256_short12":"dfa0a7a2d76c"}
  T213:428-428: {"source":"T213","lines":[428,428],"bytes":658,"LF":1,"sha256_short12":"c4caa7c12138"}
  T213:429-429: {"source":"T213","lines":[429,429],"bytes":658,"LF":1,"sha256_short12":"92b4e6d7f2f0"}
  T213:430-430: {"source":"T213","lines":[430,430],"bytes":658,"LF":1,"sha256_short12":"8dd2eb20ef99"}
  T213:431-431: {"source":"T213","lines":[431,431],"bytes":658,"LF":1,"sha256_short12":"deee5c983517"}
  T213:432-432: {"source":"T213","lines":[432,432],"bytes":658,"LF":1,"sha256_short12":"6cd881e8627c"}
  T213:433-433: {"source":"T213","lines":[433,433],"bytes":658,"LF":1,"sha256_short12":"24f698ad7c1d"}
  T213:434-434: {"source":"T213","lines":[434,434],"bytes":658,"LF":1,"sha256_short12":"48cc210d72c4"}
  T213:436-436: {"source":"T213","lines":[436,436],"bytes":489,"LF":1,"sha256_short12":"108e60970c6e"}
  T213:437-437: {"source":"T213","lines":[437,437],"bytes":333,"LF":1,"sha256_short12":"09f92c3e3e69"}
  T213:439-439: {"source":"T213","lines":[439,439],"bytes":379,"LF":1,"sha256_short12":"2898f6876570"}
  T213:482-482: {"source":"T213","lines":[482,482],"bytes":208,"LF":1,"sha256_short12":"f9fd2a97bc39"}
  T213:495-495: {"source":"T213","lines":[495,495],"bytes":169,"LF":1,"sha256_short12":"94e15a383ff4"}
  T213:496-496: {"source":"T213","lines":[496,496],"bytes":153,"LF":1,"sha256_short12":"c36110b7ef65"}
  T213:497-497: {"source":"T213","lines":[497,497],"bytes":139,"LF":1,"sha256_short12":"53e5566b252e"}
  T213:498-498: {"source":"T213","lines":[498,498],"bytes":161,"LF":1,"sha256_short12":"bf9ccf00eaf9"}
  T213:499-499: {"source":"T213","lines":[499,499],"bytes":188,"LF":1,"sha256_short12":"bf10534e358f"}
  T213:502-502: {"source":"T213","lines":[502,502],"bytes":406,"LF":1,"sha256_short12":"d7930a1fde22"}
  T213:508-508: {"source":"T213","lines":[508,508],"bytes":97,"LF":1,"sha256_short12":"97180dc2bad6"}
  T213:509-509: {"source":"T213","lines":[509,509],"bytes":105,"LF":1,"sha256_short12":"ec299c63d37b"}
  T213:510-510: {"source":"T213","lines":[510,510],"bytes":113,"LF":1,"sha256_short12":"b892234e0c08"}
  T213:511-511: {"source":"T213","lines":[511,511],"bytes":99,"LF":1,"sha256_short12":"3481935860c0"}
  T213:512-512: {"source":"T213","lines":[512,512],"bytes":105,"LF":1,"sha256_short12":"836d0db4314e"}
  T213:513-513: {"source":"T213","lines":[513,513],"bytes":92,"LF":1,"sha256_short12":"e2218997abd8"}
  T213:514-514: {"source":"T213","lines":[514,514],"bytes":103,"LF":1,"sha256_short12":"8fe26ec56390"}
  T213:515-515: {"source":"T213","lines":[515,515],"bytes":81,"LF":1,"sha256_short12":"116664248a6f"}
  T213:518-518: {"source":"T213","lines":[518,518],"bytes":224,"LF":1,"sha256_short12":"01c40d91dbab"}
  T213:519-519: {"source":"T213","lines":[519,519],"bytes":405,"LF":1,"sha256_short12":"7ca6e631ce1b"}
  T213:523-523: {"source":"T213","lines":[523,523],"bytes":331,"LF":1,"sha256_short12":"14fd3a82e478"}
  T214:1088-1088: {"source":"T214","lines":[1088,1088],"bytes":380,"LF":1,"sha256_short12":"68e009733128"}
  T214:1089-1089: {"source":"T214","lines":[1089,1089],"bytes":381,"LF":1,"sha256_short12":"3c94ebec03a1"}
  T214:1090-1090: {"source":"T214","lines":[1090,1090],"bytes":437,"LF":1,"sha256_short12":"62b493f4a087"}
  T214:1091-1091: {"source":"T214","lines":[1091,1091],"bytes":437,"LF":1,"sha256_short12":"33ebfdb29926"}
  T214:1092-1092: {"source":"T214","lines":[1092,1092],"bytes":269,"LF":1,"sha256_short12":"b06c0cb6b61a"}
  T214:1093-1093: {"source":"T214","lines":[1093,1093],"bytes":269,"LF":1,"sha256_short12":"63fe46c584fa"}
  T214:1094-1094: {"source":"T214","lines":[1094,1094],"bytes":3739,"LF":1,"sha256_short12":"97751adba662"}
  T214:1095-1095: {"source":"T214","lines":[1095,1095],"bytes":381,"LF":1,"sha256_short12":"d8c3ec024a4e"}
  T214:1096-1096: {"source":"T214","lines":[1096,1096],"bytes":381,"LF":1,"sha256_short12":"25c275d41b3b"}
  T214:1097-1097: {"source":"T214","lines":[1097,1097],"bytes":437,"LF":1,"sha256_short12":"9a0117293997"}
  T214:1098-1098: {"source":"T214","lines":[1098,1098],"bytes":437,"LF":1,"sha256_short12":"fde6dd1b1832"}
  T214:1099-1099: {"source":"T214","lines":[1099,1099],"bytes":269,"LF":1,"sha256_short12":"9406f985f6f6"}
  T214:1100-1100: {"source":"T214","lines":[1100,1100],"bytes":269,"LF":1,"sha256_short12":"c0e254b9036b"}
  T214:1101-1101: {"source":"T214","lines":[1101,1101],"bytes":443,"LF":1,"sha256_short12":"19f2be4d9bdc"}
  T214:1102-1102: {"source":"T214","lines":[1102,1102],"bytes":444,"LF":1,"sha256_short12":"a7e1b1b12b46"}
  T214:1165-1165: {"source":"T214","lines":[1165,1165],"bytes":171,"LF":1,"sha256_short12":"14c8a8887f89"}
  T214:1166-1166: {"source":"T214","lines":[1166,1166],"bytes":171,"LF":1,"sha256_short12":"cc3db36fa0ab"}
  T214:1167-1167: {"source":"T214","lines":[1167,1167],"bytes":207,"LF":1,"sha256_short12":"f3454dba2e33"}
  T214:1168-1168: {"source":"T214","lines":[1168,1168],"bytes":207,"LF":1,"sha256_short12":"bb0b9287f732"}
  T214:1171-1171: {"source":"T214","lines":[1171,1171],"bytes":145,"LF":1,"sha256_short12":"c0c2d472c87e"}
  T214:1172-1172: {"source":"T214","lines":[1172,1172],"bytes":171,"LF":1,"sha256_short12":"8234d5f94c48"}
  T214:1173-1173: {"source":"T214","lines":[1173,1173],"bytes":171,"LF":1,"sha256_short12":"29a9482a050e"}
  T214:1174-1174: {"source":"T214","lines":[1174,1174],"bytes":207,"LF":1,"sha256_short12":"a9295f0ca3e9"}
  T214:1175-1175: {"source":"T214","lines":[1175,1175],"bytes":207,"LF":1,"sha256_short12":"dccf05fe836c"}
  T214:1178-1178: {"source":"T214","lines":[1178,1178],"bytes":199,"LF":1,"sha256_short12":"c23e88b457b8"}
  T214:1179-1179: {"source":"T214","lines":[1179,1179],"bytes":201,"LF":1,"sha256_short12":"f80a0e6c89dc"}
  C285:859-977: {"source":"C285","lines":[859,977],"bytes":18948,"LF":119,"sha256_short12":"d5b67fc4b0e6"}
  I214:143-147: {"source":"I214","lines":[143,147],"bytes":4888,"LF":5,"sha256_short12":"cc1f13041755"}
  I214:171-179: {"source":"I214","lines":[171,179],"bytes":5471,"LF":9,"sha256_short12":"1f0a629effcc"}
  I215:138-139: {"source":"I215","lines":[138,139],"bytes":533,"LF":2,"sha256_short12":"f20aac6a2a8e"}
  I215:183-213: {"source":"I215","lines":[183,213],"bytes":10045,"LF":31,"sha256_short12":"f847c72c2d87"}
  AD215:85-89: {"source":"AD215","lines":[85,89],"bytes":440,"LF":5,"sha256_short12":"411e0143f67e"}
  AD215:232-232: {"source":"AD215","lines":[232,232],"bytes":532,"LF":1,"sha256_short12":"9bf230e5d9e9"}
  K215:116-117: {"source":"K215","lines":[116,117],"bytes":150,"LF":2,"sha256_short12":"96fbcac3bc0c"}
inputs_read: ["agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/facts-and-boundaries.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/facts-and-boundaries.yaml","agent-workspace/lead/MYOS2-LEAD-002/reviews/CORE-KERNEL-BLOCK-CAPACITY-VIEWS-215-review.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views-paths.dot","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/kernel-list-range-dequeue-paths.dot","mykernel/include/linux/block/blkdev.h","mykernel/sched/forkexec/exec.c","agent-workspace/lead/MYOS2-LEAD-002/184-user-yield-task-selection-contract.md","agent-workspace/lead/MYOS2-LEAD-002/215-user-brk-range-accounting-contract.md","agent-workspace/lead/MYOS2-LEAD-002/279-kernel-dcache-directory-cursor-contract.md","agent-workspace/lead/MYOS2-LEAD-002/285-kernel-block-capacity-views-contract.md","agent-workspace/lead/MYOS2-LEAD-002/286-kernel-list-range-dequeue-contract.md","agent-workspace/lead/MYOS2-LEAD-002/80-user-wait-wake-consistency-contract.md","mykernel/lib/list/double_list_const.h","mykernel/include/linux/compiler/compiler_types.h","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/deferred-findings.yaml","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/deferred-findings.yaml","mykernel/include/linux/compiler/myos_debug_option.h","mykernel/lib/list/double_list.h","mykernel/lib/list/double_list.c","mykernel/lib/list/double_list_macro.h","mykernel/lib/list/double_list_types.h","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/evidence.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-list-range-dequeue-216/evidence.md","mykernel/include/linux/kernel/err.h","mykernel/include/linux/fs/fs.h","mykernel/block/genhd.c","mykernel/include/linux/block/genhd.h","mykernel/lib/list/hash_list.h","mykernel/lib/list/hash_list_types.h","snapshots/window-211-215/round-214/reviewer-notes/original.md","snapshots/window-211-215/round-215/reviewer-notes/original.md","agent-workspace/lead/MYOS2-LEAD-002/checkpoints/2026-12-19-block-capacity-views215-reviewed-list-range-dequeue216.md","mykernel/include/linux/kernel/kdev_t.h","mykernel/sched/forkexec/kthread.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/MANIFEST.md","mykernel/include/linux/kernel/asm-generic/rwonce.h","mykernel/sched/scheduler/myos_rt.c","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-cdev-range-map-213/kernel-cdev-range-map.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-hlist-membership-214/kernel-hlist-membership.md","agent-workspace/results/MYOS2-LEAD-002-CORE-CHECK-01/kernel-block-capacity-views-215/kernel-block-capacity-views.md","mykernel/lib/lib_type_declaration.h","mykernel/include/linux/kernel/types.h"]
---

# 循环双向队列的区间移尾、身份删除与两端出队

区间移尾把连续段按原顺序接到锚前，区间外成员也保留相对顺序。七次准备调用执行 42 笔连接写，其中 6 笔同值。已在尾部、单成员和全环区间共三案的返回拓扑与入口相同。身份删除在重排后的环上前向查找，八案五次命中、三次耗尽。命中将摘下节点的两个链槽指回自身，计数减一，返回相同成员指针。

A 逐槽解析写入位置。B 先独立切分对象序列并确定端点，再展开有向边及实际槽值。h 表示 &H.anchor，X 为环外有效自链对象。每个 API 入口与返回的双向观察是夹具读数。进入源函数后只记录已执行的槽读写，图的八条边只计身份删除。

## W 八案

| 案 | 入队序 | 区间 | 移尾返回序 | q | 实比序 | 指针返回 | 删除返回序与 count | 写数：移尾/同值，摘邻接和自链/计数 | 过边 | 两图操作键 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | ---: | --- |
| W01 | ∅ | ∅ | ∅ | X | ∅ | NULL | ∅ · 0 | 0/0，0/0 | 3 | A216 L109–125 · 2238 B/17 LF/c3c557d46269 · B216 L189–203 · 2407 B/15 LF/a3d8c7511ffa |
| W02 | A | A..A | A | A | A | A | ∅ · 0 | 6/2，4/1 | 4 | A216 L149–195 · 6654 B/47 LF/06c8fcb2fcc2 · B216 L215–259 · 7243 B/45 LF/e6355aac0216 |
| W03 | A B C D E F | B..D | A E F B C D | E | A E | E | A F B C D · 5 | 6/0，4/1 | 7 | A216 L219–272 · 8202 B/54 LF/054290b286e1 · B216 L271–322 · 8889 B/52 LF/45e2072e8e4d |
| W04 | A B C D E F | A..C | D E F A B C | C | D E F A B C | C | D E F A B · 5 | 6/0，4/1 | 19 | A216 L296–377 · 11762 B/82 LF/b1e4250eea98 · B216 L334–413 · 12841 B/80 LF/3c7c7188d4da |
| W05 | A B C D E F | E..F | A B C D E F | X | A B C D E F | NULL | A B C D E F · 6 | 6/2，0/0 | 21 | A216 L401–459 · 8365 B/59 LF/5405bd48a25a · B216 L425–481 · 9122 B/57 LF/8354685af1b0 |
| W06 | A B C D E F | C..C | A B D E F C | C | A B D E F C | C | A B D E F · 5 | 6/0，4/1 | 19 | A216 L483–564 · 11762 B/82 LF/f17149af5b09 · B216 L493–572 · 12841 B/80 LF/1fa783d8d001 |
| W07 | A B C D E F | B..E | A F B C D E | h | A F B C D E | NULL | A F B C D E · 6 | 6/0，0/0 | 21 | A216 L588–646 · 8365 B/59 LF/516eb1a5b7a6 · B216 L584–640 · 9122 B/57 LF/946024042b16 |
| W08 | A B C D E F | A..F | A B C D E F | A | A | A | B C D E F · 5 | 6/2，4/1 | 4 | A216 L670–716 · 7312 B/47 LF/ae8172b9de8e · B216 L652–696 · 7901 B/45 LF/9883e0ec1909 |

八案各自保留初始化 tmp、宏赋首地址、实际 guard、成员身份比较及选到的 advance。末 guard 对 h 比较后，W01、W05、W07 内层返回 bool false，外层返回 List_s * NULL。W07 的查询参数本身是 h，锚只参与 guard。身份删除无 count 判断及摘首/摘尾调用。命中路径先测试六项链验证，给定对象上各比较均为 int 0，逻辑或链到末项，返回 bool true。随后相邻两笔、节点自链两笔及 count-- 各入实际事件。

移尾的第三、第四笔使用第二笔之后的 head->prev。W05 第三笔重新取原区间前驱 D，在 W02 和 W08 则重新取 h。两图按物理槽记了首尾端点同一对象和头部自链时的写值。单节点 C01 路线每次为两笔摘链加四笔插入，其端点是本次摘链后再取。

## S 连续出队

| 步 | 调用 | 返回 | 前向返回队列 | count 前→后 | 端点读取 | 邻接/自链写 | 两图源段 |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| S1 | bulk B C | void | A D E B C | 5→5 | — | 6 | A216 L727–739 · 2940 B/13 LF/7d57eadda690 · B216 L697–707 · 2994 B/11 LF/ce072c9ddf71 |
| S2 | pop head | List_s * A | D E B C | 5→4 | h.next=A | 4 | A216 L740–779 · 6150 B/40 LF/759e98c98915 · B216 L708–745 · 6420 B/38 LF/36f177110a92 |
| S3 | pop tail | List_s * C | D E B | 4→3 | h.prev=C | 4 | A216 L780–819 · 6074 B/40 LF/9284b0ee1d16 · B216 L746–783 · 6344 B/38 LF/bf6495a4aff6 |
| S4 | delete C | List_s * NULL | D E B | 3→3 | — | 0 | A216 L820–857 · 5332 B/38 LF/5a1f43ce7d9c · B216 L784–819 · 5586 B/36 LF/1b46215d2b65 |
| S5 | pop tail | List_s * B | D E | 3→2 | h.prev=B | 4 | A216 L858–897 · 5998 B/40 LF/160bebe730a5 · B216 L820–857 · 6268 B/38 LF/2241c822f3f2 |
| S6 | pop head | List_s * D | E | 2→1 | h.next=D | 4 | A216 L898–937 · 5922 B/40 LF/0aea58929c95 · B216 L858–895 · 6192 B/38 LF/3ce74be0375e |
| S7 | pop tail | List_s * E | ∅ | 1→0 | h.prev=E | 4 | A216 L938–977 · 5848 B/40 LF/0b4d7a96a9cc · B216 L896–933 · 6118 B/38 LF/e86bdbce3467 |
| S8 | pop head | List_s * NULL | ∅ | 0→0 | — | 0 | A216 L978–986 · 1435 B/9 LF/c5472db38e09 · B216 L934–940 · 1457 B/7 LF/386ec7b56634 |
| S9 | pop tail | List_s * NULL | ∅ | 0→0 | — | 0 | A216 L987–994 · 1429 B/8 LF/3c5d387bcf39 · B216 L941–947 · 1457 B/7 LF/7b40c9604df2 |

S4 使用 S3 已摘下并自链的 C，指针仍有效，三次成员比较均未命中。S8 与 S9 各读 count 为 0 并返回 NULL，端点读取次数为零。S 有 7 次实做 count 检查、5 次实际 count 写、18 个操作前后外部快照。

## C 独立对照

| 案/路线 | 各次返回和前向次序 | 邻接/自链及 count 写（同值） | 最终 count |
| --- | --- | ---: | ---: |
| C01/range | void → A E F B C D | 6（0） | 6 |
| C01/individual | void → A C D E F B；void → A D E F B C；void → A E F B C D | 18（0） | 6 |
| C02/tail_head | void → A B C D E F；List_s * F → A B C D E；List_s * A → B C D E | 16（2） | 4 |
| C02/head_tail | void → A B C D E F；List_s * A → B C D E F；List_s * F → B C D E | 16（2） | 4 |

C01 两个独立存储副本按同名对象一一对应后，返回处的双向槽、锚两端和 count 一致。C02 调用先后分别返回 F、A 和 A、F，中间队列不同，终点同为 B C D E。最初的 E..F 移尾各含两笔同值写。上述前后快照和真实调用的返回均单列。

调度摘首见 myos_rt.c L24，创建队列摘尾见 kthread.c L351，注销格式按成员摘除见 exec.c L55。这些位置支持各接口用途，区间移尾与后续操作的组合来自 286 的夹具。

## 六项文档补正

补正提交独审。原第 215 批的文档退回、R211-02 和 D00-211 已签闭以及六项仍开，均保留其原时点。

### R214-01 四个宏操作数

| 时点 | 头实参 | 宏 token | 物理成员声明 | 实体直接取址 | const 访问左值/转换前取址 | 加载值 / ! 后 int | 两路原事件 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| before-J | const HList_hdr_s * &J | h->first | J.first，HList_s * | &J.first，HList_s ** | h->first 为 HList_s * const；&(h->first) 为 HList_s * const * | HList_s * &C / int 0 | A214 L919–921 · 443 B/3 LF/5954fbbfa9ae · B214 L885–887 · 464 B/3 LF/f70af96c9d9f |
| before-K | const HList_hdr_s * &K | h->first | K.first，HList_s * | &K.first，HList_s ** | h->first 为 HList_s * const；&(h->first) 为 HList_s * const * | HList_s * NULL / int 1 | A214 L922–924 · 445 B/3 LF/f77dc286604d · B214 L888–890 · 466 B/3 LF/95b906ef43cb |
| after-J | const HList_hdr_s * &J | h->first | J.first，HList_s * | &J.first，HList_s ** | h->first 为 HList_s * const；&(h->first) 为 HList_s * const * | HList_s * NULL / int 1 | A214 L956–958 · 445 B/3 LF/b444bc33002a · B214 L922–924 · 466 B/3 LF/3b6e64b2bbda |
| after-K | const HList_hdr_s * &K | h->first | K.first，HList_s * | &K.first，HList_s ** | h->first 为 HList_s * const；&(h->first) 为 HList_s * const * | HList_s * &C / int 0 | A214 L959–961 · 443 B/3 LF/566cbd567f08 · B214 L925–927 · 464 B/3 LF/2f4df1b000b3 |

READ_ONCE 按 RO L45–52 展开，CT 的 _Generic 默认路径保留指针表达式，宏内转换显式得到按 const volatile 限定的指针槽读取，值转换得到 HList_s *。固定定义的 ! 返回 int。C285 L933 的 HList_s ** 可用来描述可写实体直接取址，宏内强制转换前取址按上表。

### R214-02 十二个简表

两图各 85 个原步。D214 的旧摘录每图给 54 个事件指针、漏 31 个指针，指针条目不展开载荷。D215 全量的空省略列表是全量投影自身的声明。E215 每个简表均有事件、状态及全件键，未展示事件载荷、完整状态与 W 格载荷。E216 的每一行另列本件展示字段、原步号与其载荷的省略差集。它保留 W 案七格坐标及全件键，完整值见 D216；S 在 W 八案分母外。

### R215-01 关系比较及函数返回

在 215 的 64 位 size_t 夹具中，IS_ERR_VALUE 以 size_t 关系比较产生 int，阈值为 2^64−4095。W01、W03、W07、W08 的 &Q 在阈值下，对应 int 0 和函数 bool false。W04、W06、C02 的 −ENXIO 编码为 2^64−6，对应 int 1 和函数 bool true。两图各七组实际调用、比较、返回及接收位置分别逐行订正。W02、W05 以零容量跳过。

### R215-02 C02 实参与内外返

| 层 | 调用者与被调者 | 实参表达式、类型和值 | 实回及消费 | 两份旧图实际位置 |
| --- | --- | --- | --- | --- |
| C02 包装器 | 夹具 → disk_scan_partitions | &G，gendisk_s *；FMODE_READ，fmode_t 1 | 夹具收 int −6 | A215 L978 · 171 B/1 LF/bd416e4cd65b · B215 L947 · 180 B/1 LF/0e85305e17c6 |
| C02 内部查询 | disk_scan_partitions → blkdev_get_by_dev | disk_devt(disk)，dev_t 8388611；mode，fmode_t 1 | blk_dev_s * 错误指针赋给 bdev | A215 L982 · 161 B/1 LF/050f6bc191a1 · B215 L951 · 170 B/1 LF/fd24b85878a9 |
| C02 错误转换 | 包装器 → PTR_ERR | bdev 经 const void * 接收 | long −6 转为包装器 int −6 | A215 L989–991，B215 L958–960 |
| W02 登记 | myos_device_add_disk | 容量 0，查询和扫描均跳过 | 原登记 int −22 | A215 L629–633，B215 L613–617 |

C02 是一次独立直接调用，因此登记外返次数为零。非零普通 W 案的扫描返回由登记层弃用，登记仍交回自己的 ret。

### R215-03 64 个原技术登记

D216 和 E216 分别列出 64 个真实原对象、原 YAML 根和数组位置、范围及摘要，并各自核回旧 D215/E215 指针。U197-01 的 OD197 L40 是合同摘录，真实登记为 OD197 L252 的 new_technical_gaps[0]，12 个键。U209-01 的原根授权、所需证据、重开条件、真实运行阻断 true 与有界模型阻断 false 均照录。A/B 两路 W03 的 C.next=a 属静态邻接见证。U215-01 在 D215 单列，原授权和 12 份见证继续有效。

### R215-04 T215 L363 已取得事项逐项补出处

T215 L308 是历史索引，L363 是当时作者的复述。C285 L859–977、I214 L143–147/L171–179 只用来核当时要求。以下当批数据从实际 D215/E215 及所列原动作取回。续用 R211-02 的证据关系，再签次数为零。

| 旧正文命题 | 215 冻结实物与用途 | 逐条交叉核对与本次取值位置 |
| --- | --- | --- |
| L363 案名/值 01 W01 | D215 L4845 · 2600 B/1 LF/9815431f1489 / E215 L4106 · 1355 B/1 LF/318088a0a7df；案名原字 A213 L2608 · 7 B/1 LF/42f6730b0019；有值 {"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"out":2} | M213 L207 · 224 B/1 LF/ddf1d6dd8574；A 结果 A213 L2609 · 1114 B/1 LF/a9f154ced0b5；B 结果 B213 L2604 · 1116 B/1 LF/6cf6a0a9b0cc；E216 关系 001 |
| L363 案名/值 02 W02 | D215 L4846 · 2604 B/1 LF/cbb005cd2d5f / E215 L4107 · 1359 B/1 LF/b4091357517d；案名原字 A213 L2641 · 7 B/1 LF/c98fcb36d06c；有值 {"top_return":{"type":"kobj_s *","value":"&tty_cdev.kobj"},"out":0} | M213 L207 · 224 B/1 LF/ddf1d6dd8574；A 结果 A213 L2642 · 1434 B/1 LF/390011a3c863；B 结果 B213 L2635 · 1436 B/1 LF/6032eb31120d；E216 关系 002 |
| L363 案名/值 03 W03 | D215 L4847 · 2608 B/1 LF/2d734e4896e9 / E215 L4108 · 1363 B/1 LF/f7aa1cb2d893；案名原字 A213 L2674 · 7 B/1 LF/74825ec671a1；有值 {"top_return":{"type":"kobj_s *","value":"&console_cdev.kobj"},"out":0} | M213 L207 · 224 B/1 LF/ddf1d6dd8574；A 结果 A213 L2675 · 1770 B/1 LF/c98a0d090bbc；B 结果 B213 L2666 · 1772 B/1 LF/9e878edfb957；E216 关系 003 |
| L363 案名/值 04 W04 | D215 L4848 · 2600 B/1 LF/35c0b838e21f / E215 L4109 · 1355 B/1 LF/704e1d1af219；案名原字 A213 L2707 · 7 B/1 LF/fa3e7546ef75；有值 {"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"out":4} | M213 L207 · 224 B/1 LF/ddf1d6dd8574；A 结果 A213 L2708 · 2290 B/1 LF/8bf4cb1c6c6d；B 结果 B213 L2697 · 2292 B/1 LF/be68276fdc19；E216 关系 004 |
| L363 案名/值 05 W05 | D215 L4849 · 2601 B/1 LF/b1c7486229d7 / E215 L4110 · 1356 B/1 LF/ac42911c6748；案名原字 A213 L2762 · 7 B/1 LF/a214e6867d12；有值 {"top_return":{"type":"kobj_s *","value":"&Alias.kobj"},"out":1} | M213 L207 · 224 B/1 LF/ddf1d6dd8574；A 结果 A213 L2763 · 2213 B/1 LF/b0b535ff92df；B 结果 B213 L2750 · 2215 B/1 LF/b3d5c0538552；E216 关系 005 |
| L363 案名/值 06 W06 | D215 L4850 · 2600 B/1 LF/63428aa5fbd4 / E215 L4111 · 1355 B/1 LF/8d17f6e31708；案名原字 A213 L2811 · 7 B/1 LF/c5b84072c425；有值 {"top_return":{"type":"kobj_s *","value":"NULL"},"out":5242882} | M213 L207 · 224 B/1 LF/ddf1d6dd8574；A 结果 A213 L2812 · 2852 B/1 LF/90757599edb9；B 结果 B213 L2797 · 2854 B/1 LF/9728bb54a619；E216 关系 006 |
| L363 案名/值 07 W07 | D215 L4851 · 2600 B/1 LF/79ee565c8220 / E215 L4112 · 1355 B/1 LF/18eae8d91123；案名原字 A213 L2914 · 7 B/1 LF/3a349fd4cc1e；有值 {"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"out":0} | M213 L207 · 224 B/1 LF/ddf1d6dd8574；A 结果 A213 L2915 · 1120 B/1 LF/a7087d60d401；B 结果 B213 L2898 · 1122 B/1 LF/062d3bae8995；E216 关系 007 |
| L363 案名/值 08 W08 | D215 L4852 · 2591 B/1 LF/303d0deb7b13 / E215 L4113 · 1348 B/1 LF/2c95106ed826；案名原字 A213 L2947 · 7 B/1 LF/7fba46ff65fe；有值 {"top_return":{"type":"kobj_s *","value":"NULL"},"out":-7} | M213 L207 · 224 B/1 LF/ddf1d6dd8574；A 结果 A213 L2948 · 686 B/1 LF/a750102909ab；B 结果 B213 L2929 · 688 B/1 LF/b28dba27d9d3；E216 关系 008 |
| L363 案名/值 09 S1 | D215 L4853 · 5562 B/1 LF/b20b7efb8159 / E215 L4114 · 4235 B/1 LF/e0ade316ad06；案名原字 A213 L2399 · 6 B/1 LF/9b46f50c1a6f；有值 {"interval":[{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},{"type":"dev_t (unsigned int)","decimal":5242882,"hex":"0x500002","major":5,"minor":2}],"major_span":[4,5],"insertion":[{"index":4,"slot_index":4,"insertion_slot":"&D.probes[4]","before":{"slot":"&D.probes[4]","head":"B0","nodes":[{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}},{"index":5,"slot_index":5,"insertion_slot":"&D.probes[5]","before":{"slot":"&D.probes[5]","head":"B0","nodes":[{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[5]","head":"P(Wide,1)","nodes":[{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}}],"entry":{"obj":"&Wide","mkdev_args":[4,1048574],"mkdev_types":["unsigned int","unsigned int"],"count_literal_type":"unsigned int","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"count":5,"count_parameter_type":"unsigned int"},"previous_object":{"dev":{"type":"dev_t (unsigned int)","decimal":0,"hex":"0x0","major":0,"minor":0},"count":0},"current_object":{"dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"count":5},"map_return":0,"cdev_return":0} | T213 L482 · 208 B/1 LF/f9fd2a97bc39；A 结果 A213 L2400 · 4309 B/1 LF/038fcf391fce；B 结果 B213 L2403 · 4310 B/1 LF/0a55c7861e37；E216 关系 009 |
| L363 案名/值 10 W01 | D215 L4854 · 2930 B/1 LF/94834562b4b3 / E215 L4115 · 1672 B/1 LF/10b4d5c1ede2；案名原字 A213 L2608 · 7 B/1 LF/42f6730b0019；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"snapshot":"S1","out_initial":-7},"selected":[{"probe":"P(Wide,1)","data":"&Wide","get":"exact_match","return_":"&Wide.kobj","out":2,"best_before":18446744073709551615,"best_after":4,"range":[5242878,5242882]}],"top_return":{"type":"kobj_s *","value":"&Wide.kobj"}} | T213 L482 · 208 B/1 LF/f9fd2a97bc39；A 结果 A213 L2609 · 1114 B/1 LF/a9f154ced0b5；B 结果 B213 L2604 · 1116 B/1 LF/6cf6a0a9b0cc；E216 关系 010 |
| L363 案名/值 11 W02 | D215 L4855 · 2946 B/1 LF/d0539be6dfdf / E215 L4116 · 1688 B/1 LF/965940618814；案名原字 A213 L2641 · 7 B/1 LF/c98fcb36d06c；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"snapshot":"S2","out_initial":-7},"selected":[{"probe":"P(tty_cdev,0)","data":"&tty_cdev","get":"exact_match","return_":"&tty_cdev.kobj","out":0,"best_before":18446744073709551615,"best_after":0,"range":[5242880,5242880]}],"top_return":{"type":"kobj_s *","value":"&tty_cdev.kobj"}} | T213 L482 · 208 B/1 LF/f9fd2a97bc39；A 结果 A213 L2642 · 1434 B/1 LF/390011a3c863；B 结果 B213 L2635 · 1436 B/1 LF/6032eb31120d；E216 关系 011 |
| L363 案名/值 12 C01 | D215 L4856 · 3214 B/1 LF/fe513efbbdbd / E215 L4117 · 1920 B/1 LF/183d04cd4927；案名原字 A213 L2964 · 7 B/1 LF/b667bea976c0；有值 {"entry":{"obj":"&F","mkdev_args":null,"mkdev_types":null,"count_literal_type":"unsigned int","dev":{"type":"dev_t (unsigned int)","decimal":0,"hex":"0x0","major":0,"minor":0},"count":1,"count_parameter_type":"unsigned int","expression":"WHITEOUT_DEV (int 0)"},"previous_object":{"dev":{"type":"dev_t (unsigned int)","decimal":9437191,"hex":"0x900007","major":9,"minor":7},"count":7},"current_object":{"dev":{"type":"dev_t (unsigned int)","decimal":0,"hex":"0x0","major":0,"minor":0},"count":1},"map_return":"NOT_REACHED","cdev_return":-16} | T213 L482 · 208 B/1 LF/f9fd2a97bc39；A 结果 A213 L2965 · 676 B/1 LF/354be52a826d；B 结果 B213 L2944 · 678 B/1 LF/b24f40d55240；E216 关系 012 |
| L363 案名/值 13 C02 | D215 L4857 · 3547 B/1 LF/a3b6c004e7b2 / E215 L4118 · 2217 B/1 LF/fabd5b8be513；案名原字 A213 L2974 · 7 B/1 LF/4e0a3be3f049；有值 {"interval":[{"type":"dev_t (unsigned int)","decimal":8388611,"hex":"0x800003","major":8,"minor":3},{"type":"dev_t (unsigned int)","decimal":8388612,"hex":"0x800004","major":8,"minor":4}],"major_span":[8,8],"insertion":[],"entry":{"obj":"&G","mkdev_args":[8,3],"mkdev_types":["unsigned int","unsigned int"],"count_literal_type":"unsigned int","dev":{"type":"dev_t (unsigned int)","decimal":8388611,"hex":"0x800003","major":8,"minor":3},"count":2,"count_parameter_type":"unsigned int"},"previous_object":{"dev":{"type":"dev_t (unsigned int)","decimal":9437191,"hex":"0x900007","major":9,"minor":7},"count":7},"current_object":{"dev":{"type":"dev_t (unsigned int)","decimal":8388611,"hex":"0x800003","major":8,"minor":3},"count":2},"map_return":-12,"cdev_return":-12} | T213 L482 · 208 B/1 LF/f9fd2a97bc39；A 结果 A213 L2975 · 892 B/1 LF/b487bbc360e3；B 结果 B213 L2952 · 894 B/1 LF/b1510d509796；E216 关系 013 |
| L363 案名/值 14 S0 | D215 L4858 · 2870 B/1 LF/d0cc20734bfa / E215 L4119 · 1632 B/1 LF/e4b95daba11c；案名原字 A213 L1611 · 6 B/1 LF/4d472d3ce264；有值 {"entry":"chrdev_init()","snapshot":{"map":"D","slots":"D.probes[0..254]=B0","distinct_nodes":1,"fields":{"dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *"},"next":"NULL"}} | T213 L495 · 169 B/1 LF/94e15a383ff4；A 结果 A213 L1612 · 357 B/1 LF/aec325924ad8；B 结果 B213 L1617 · 358 B/1 LF/7607dfa9c984；E216 关系 014 |
| L363 案名/值 15 S1 | D215 L4859 · 6439 B/1 LF/169d838221b4 / E215 L4120 · 5127 B/1 LF/4fcce29c5171；案名原字 A213 L2399 · 6 B/1 LF/9b46f50c1a6f；有值 {"interval":[{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},{"type":"dev_t (unsigned int)","decimal":5242882,"hex":"0x500002","major":5,"minor":2}],"major_span":[4,5],"n":2,"allocation":"&P(Wide,0)","insertion":[{"index":4,"slot_index":4,"insertion_slot":"&D.probes[4]","before":{"slot":"&D.probes[4]","head":"B0","nodes":[{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}},{"index":5,"slot_index":5,"insertion_slot":"&D.probes[5]","before":{"slot":"&D.probes[5]","head":"B0","nodes":[{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[5]","head":"P(Wide,1)","nodes":[{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}}],"snapshot":{"nondefault":[{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},{"slot":"&D.probes[5]","head":"P(Wide,1)","nodes":[{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}],"other_slots":"B0","cdev_fields_changed":{"dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"count":5}},"map_return":0,"cdev_return":0} | T213 L496 · 153 B/1 LF/c36110b7ef65；A 结果 A213 L2400 · 4309 B/1 LF/038fcf391fce；B 结果 B213 L2403 · 4310 B/1 LF/0a55c7861e37；E216 关系 015 |
| L363 案名/值 16 S2 | D215 L4860 · 6321 B/1 LF/9cee5d3e434b / E215 L4121 · 5009 B/1 LF/c1984b788acb；案名原字 A213 L2463 · 6 B/1 LF/6fd9bb3bf162；有值 {"interval":[{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0}],"major_span":[5,5],"n":1,"allocation":"&P(tty_cdev,0)","insertion":[{"index":5,"slot_index":5,"insertion_slot":"&D.probes[5]","before":{"slot":"&D.probes[5]","head":"P(Wide,1)","nodes":[{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[5]","head":"P(tty_cdev,0)","nodes":[{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}}],"snapshot":{"nondefault":[{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},{"slot":"&D.probes[5]","head":"P(tty_cdev,0)","nodes":[{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}],"other_slots":"B0","cdev_fields_changed":{"dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"count":1}},"map_return":0,"cdev_return":0} | T213 L497 · 139 B/1 LF/53e5566b252e；A 结果 A213 L2464 · 4214 B/1 LF/57d95be893d2；B 结果 B213 L2465 · 4215 B/1 LF/f2f2883b93dd；E216 关系 016 |
| L363 案名/值 17 S3 | D215 L4861 · 7259 B/1 LF/6ab4b99e11e3 / E215 L4122 · 5946 B/1 LF/eaeb4779ba4f；案名原字 A213 L2508 · 6 B/1 LF/4f7822568ba0；有值 {"interval":[{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1}],"major_span":[5,5],"n":1,"allocation":"&P(console_cdev,0)","insertion":[{"index":5,"slot_index":5,"insertion_slot":"&D.probes[5]","before":{"slot":"&D.probes[5]","head":"P(tty_cdev,0)","nodes":[{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}}],"snapshot":{"nondefault":[{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}],"other_slots":"B0","cdev_fields_changed":{"dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"count":1}},"map_return":0,"cdev_return":0} | T213 L498 · 161 B/1 LF/bf9ccf00eaf9；A 结果 A213 L2509 · 5162 B/1 LF/98badcb0b664；B 结果 B213 L2508 · 5163 B/1 LF/ca292aad4c34；E216 关系 017 |
| L363 案名/值 18 S4 | D215 L4862 · 8187 B/1 LF/3c3db9fc5289 / E215 L4123 · 6874 B/1 LF/66459f762dfb；案名原字 A213 L2553 · 6 B/1 LF/d511abcfecf7；有值 {"interval":[{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},{"type":"dev_t (unsigned int)","decimal":272629768,"hex":"0x10400008","major":260,"minor":8}],"major_span":[260,260],"n":1,"allocation":"&P(Alias,0)","insertion":[{"index":260,"slot_index":5,"insertion_slot":"&P(tty_cdev,0).next","before":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Alias,0)"},{"id":"P(Alias,0)","dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"range":2,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Alias","data_type":"void *","next_slot":"&P(Alias,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}}],"snapshot":{"nondefault":[{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Alias,0)"},{"id":"P(Alias,0)","dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"range":2,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Alias","data_type":"void *","next_slot":"&P(Alias,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}],"other_slots":"B0","cdev_fields_changed":{"dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"count":2}},"map_return":0,"cdev_return":0} | T213 L499 · 188 B/1 LF/bf10534e358f；A 结果 A213 L2554 · 6048 B/1 LF/415ad25e4261；B 结果 B213 L2551 · 6049 B/1 LF/344a42ebfdce；E216 关系 018 |
| L363 案名/值 19 S3 | D215 L4863 · 7246 B/1 LF/3b8cf68cc349 / E215 L4124 · 5933 B/1 LF/916fd9ec4f8f；案名原字 A213 L2508 · 6 B/1 LF/4f7822568ba0；有值 {"interval":[{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1}],"major_span":[5,5],"n":1,"allocation":"&P(console_cdev,0)","insertion":[{"index":5,"slot_index":5,"insertion_slot":"&D.probes[5]","before":{"slot":"&D.probes[5]","head":"P(tty_cdev,0)","nodes":[{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}}],"snapshot":{"nondefault":[{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}],"other_slots":"B0","cdev_fields_changed":{"dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"count":1}},"map_return":0,"cdev_return":0} | T213 L502 · 406 B/1 LF/d7930a1fde22；A 结果 A213 L2509 · 5162 B/1 LF/98badcb0b664；B 结果 B213 L2508 · 5163 B/1 LF/ca292aad4c34；E216 关系 019 |
| L363 案名/值 20 S4 | D215 L4864 · 8174 B/1 LF/2c594851381b / E215 L4125 · 6861 B/1 LF/b95aab3009a5；案名原字 A213 L2553 · 6 B/1 LF/d511abcfecf7；有值 {"interval":[{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},{"type":"dev_t (unsigned int)","decimal":272629768,"hex":"0x10400008","major":260,"minor":8}],"major_span":[260,260],"n":1,"allocation":"&P(Alias,0)","insertion":[{"index":260,"slot_index":5,"insertion_slot":"&P(tty_cdev,0).next","before":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"after":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Alias,0)"},{"id":"P(Alias,0)","dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"range":2,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Alias","data_type":"void *","next_slot":"&P(Alias,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}}],"snapshot":{"nondefault":[{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Alias,0)"},{"id":"P(Alias,0)","dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"range":2,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Alias","data_type":"void *","next_slot":"&P(Alias,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]}],"other_slots":"B0","cdev_fields_changed":{"dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"count":2}},"map_return":0,"cdev_return":0} | T213 L502 · 406 B/1 LF/d7930a1fde22；A 结果 A213 L2554 · 6048 B/1 LF/415ad25e4261；B 结果 B213 L2551 · 6049 B/1 LF/344a42ebfdce；E216 关系 020 |
| L363 案名/值 21 W01 | D215 L4865 · 4482 B/1 LF/5eca6bd27323 / E215 L4126 · 4915 B/1 LF/6a87371093d9；案名原字 A213 L2608 · 7 B/1 LF/42f6730b0019；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"snapshot":"S1","out_initial":-7},"bucket":{"slot":"&D.probes[5]","head":"P(Wide,1)","nodes":[{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"selected":[{"probe":"P(Wide,1)","data":"&Wide","get":"exact_match","return_":"&Wide.kobj","out":2,"best_before":18446744073709551615,"best_after":4,"range":[5242878,5242882]}],"out":2,"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"terminal":"FOUND"} | T213 L508 · 97 B/1 LF/97180dc2bad6；A 结果 A213 L2609 · 1114 B/1 LF/a9f154ced0b5；B 结果 B213 L2604 · 1116 B/1 LF/6cf6a0a9b0cc；E216 关系 021 |
| L363 案名/值 22 W02 | D215 L4866 · 4800 B/1 LF/87002176957d / E215 L4127 · 5232 B/1 LF/1056c53351d7；案名原字 A213 L2641 · 7 B/1 LF/c98fcb36d06c；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"snapshot":"S2","out_initial":-7},"bucket":{"slot":"&D.probes[5]","head":"P(tty_cdev,0)","nodes":[{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"selected":[{"probe":"P(tty_cdev,0)","data":"&tty_cdev","get":"exact_match","return_":"&tty_cdev.kobj","out":0,"best_before":18446744073709551615,"best_after":0,"range":[5242880,5242880]}],"out":0,"top_return":{"type":"kobj_s *","value":"&tty_cdev.kobj"},"terminal":"FOUND"} | T213 L509 · 105 B/1 LF/ec299c63d37b；A 结果 A213 L2642 · 1434 B/1 LF/390011a3c863；B 结果 B213 L2635 · 1436 B/1 LF/6032eb31120d；E216 关系 022 |
| L363 案名/值 23 W03 | D215 L4867 · 5132 B/1 LF/6c8a31d7c8f2 / E215 L4128 · 5564 B/1 LF/40499709c281；案名原字 A213 L2674 · 7 B/1 LF/74825ec671a1；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"snapshot":"S3","out_initial":-7},"bucket":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"selected":[{"probe":"P(console_cdev,0)","data":"&console_cdev","get":"exact_match","return_":"&console_cdev.kobj","out":0,"best_before":18446744073709551615,"best_after":0,"range":[5242881,5242881]}],"out":0,"top_return":{"type":"kobj_s *","value":"&console_cdev.kobj"},"terminal":"FOUND"} | T213 L510 · 113 B/1 LF/b892234e0c08；A 结果 A213 L2675 · 1770 B/1 LF/c98a0d090bbc；B 结果 B213 L2666 · 1772 B/1 LF/9e878edfb957；E216 关系 023 |
| L363 案名/值 24 W04 | D215 L4868 · 5393 B/1 LF/7e48349ca66b / E215 L4129 · 5810 B/1 LF/ea718d867901；案名原字 A213 L2707 · 7 B/1 LF/fa3e7546ef75；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242882,"hex":"0x500002","major":5,"minor":2},"snapshot":"S4","out_initial":-7},"bucket":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Alias,0)"},{"id":"P(Alias,0)","dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"range":2,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Alias","data_type":"void *","next_slot":"&P(Alias,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"selected":[{"probe":"P(Wide,1)","data":"&Wide","get":"exact_match","return_":"&Wide.kobj","out":4,"best_before":18446744073709551615,"best_after":4,"range":[5242878,5242882]}],"out":4,"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"terminal":"FOUND"} | T213 L511 · 99 B/1 LF/3481935860c0；A 结果 A213 L2708 · 2290 B/1 LF/8bf4cb1c6c6d；B 结果 B213 L2697 · 2292 B/1 LF/be68276fdc19；E216 关系 024 |
| L363 案名/值 25 W05 | D215 L4869 · 5408 B/1 LF/ae7b63cd0254 / E215 L4130 · 5824 B/1 LF/eece43080e20；案名原字 A213 L2762 · 7 B/1 LF/a214e6867d12；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":272629768,"hex":"0x10400008","major":260,"minor":8},"snapshot":"S4","out_initial":-7},"bucket":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Alias,0)"},{"id":"P(Alias,0)","dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"range":2,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Alias","data_type":"void *","next_slot":"&P(Alias,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"selected":[{"probe":"P(Alias,0)","data":"&Alias","get":"exact_match","return_":"&Alias.kobj","out":1,"best_before":18446744073709551615,"best_after":1,"range":[272629767,272629768]}],"out":1,"top_return":{"type":"kobj_s *","value":"&Alias.kobj"},"terminal":"FOUND"} | T213 L512 · 105 B/1 LF/836d0db4314e；A 结果 A213 L2763 · 2213 B/1 LF/b0b535ff92df；B 结果 B213 L2750 · 2215 B/1 LF/b3d5c0538552；E216 关系 025 |
| L363 案名/值 26 W06 | D215 L4870 · 5416 B/1 LF/32eb18d56b33 / E215 L4131 · 5815 B/1 LF/dcaf053e89de；案名原字 A213 L2811 · 7 B/1 LF/c5b84072c425；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242883,"hex":"0x500003","major":5,"minor":3},"snapshot":"S4","out_initial":-7},"bucket":{"slot":"&D.probes[5]","head":"P(console_cdev,0)","nodes":[{"id":"P(console_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242881,"hex":"0x500001","major":5,"minor":1},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&console_cdev","data_type":"void *","next_slot":"&P(console_cdev,0).next","next":"P(tty_cdev,0)"},{"id":"P(tty_cdev,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"range":1,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&tty_cdev","data_type":"void *","next_slot":"&P(tty_cdev,0).next","next":"P(Alias,0)"},{"id":"P(Alias,0)","dev":{"type":"dev_t (unsigned int)","decimal":272629767,"hex":"0x10400007","major":260,"minor":7},"range":2,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Alias","data_type":"void *","next_slot":"&P(Alias,0).next","next":"P(Wide,1)"},{"id":"P(Wide,1)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,1).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"selected":[{"probe":"B0","data":"NULL","get":"base_probe","return_":"NULL","out":5242882,"best_before":18446744073709551615,"best_after":18446744073709551614,"range":[1,18446744073709551615]}],"out":5242882,"top_return":{"type":"kobj_s *","value":"NULL"},"terminal":"NULL_RETURN"} | T213 L513 · 92 B/1 LF/e2218997abd8；A 结果 A213 L2812 · 2852 B/1 LF/90757599edb9；B 结果 B213 L2797 · 2854 B/1 LF/9728bb54a619；E216 关系 026 |
| L363 案名/值 27 W07 | D215 L4871 · 4490 B/1 LF/d45e7f190baa / E215 L4132 · 4922 B/1 LF/38c7b0a225b3；案名原字 A213 L2914 · 7 B/1 LF/3a349fd4cc1e；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"snapshot":"S4","out_initial":-7},"bucket":{"slot":"&D.probes[4]","head":"P(Wide,0)","nodes":[{"id":"P(Wide,0)","dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"range":5,"range_type":"unsigned long","get":"exact_match","get_type":"kobj_probe_t *","data":"&Wide","data_type":"void *","next_slot":"&P(Wide,0).next","next":"B0"},{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"selected":[{"probe":"P(Wide,0)","data":"&Wide","get":"exact_match","return_":"&Wide.kobj","out":0,"best_before":18446744073709551615,"best_after":4,"range":[5242878,5242882]}],"out":0,"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"terminal":"FOUND"} | T213 L514 · 103 B/1 LF/8fe26ec56390；A 结果 A213 L2915 · 1120 B/1 LF/a7087d60d401；B 结果 B213 L2898 · 1122 B/1 LF/062d3bae8995；E216 关系 027 |
| L363 案名/值 28 W08 | D215 L4872 · 4015 B/1 LF/e958332a1e12 / E215 L4133 · 4428 B/1 LF/f429cd977823；案名原字 A213 L2947 · 7 B/1 LF/7fba46ff65fe；有值 {"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":0,"hex":"0x0","major":0,"minor":0},"snapshot":"S0","out_initial":-7},"bucket":{"slot":"&D.probes[0]","head":"B0","nodes":[{"id":"B0","dev":{"type":"dev_t (unsigned int)","decimal":1,"hex":"0x1","major":0,"minor":1},"range":18446744073709551615,"range_type":"unsigned long","get":"base_probe","get_type":"kobj_probe_t *","data":"NULL","data_type":"void *","next_slot":"&B0.next","next":"NULL"}]},"selected":[],"out":-7,"top_return":{"type":"kobj_s *","value":"NULL"},"terminal":"NULL_RETURN"} | T213 L515 · 81 B/1 LF/116664248a6f；A 结果 A213 L2948 · 686 B/1 LF/a750102909ab；B 结果 B213 L2929 · 688 B/1 LF/b28dba27d9d3；E216 关系 028 |
| L363 案名/值 29 W01 | D215 L4873 · 2976 B/1 LF/230885a7ea45 / E215 L4134 · 1712 B/1 LF/36fe023f6564；案名原字 A213 L2608 · 7 B/1 LF/42f6730b0019；有值 {"selected":[{"probe":"P(Wide,1)","data":"&Wide","get":"exact_match","return_":"&Wide.kobj","out":2,"best_before":18446744073709551615,"best_after":4,"range":[5242878,5242882]}],"out":2,"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"snapshot":"S1","out_initial":-7}} | T213 L518 · 224 B/1 LF/01c40d91dbab；A 结果 A213 L2609 · 1114 B/1 LF/a9f154ced0b5；B 结果 B213 L2604 · 1116 B/1 LF/6cf6a0a9b0cc；E216 关系 029 |
| L363 案名/值 30 W02 | D215 L4874 · 2992 B/1 LF/2d237b42ea3b / E215 L4135 · 1728 B/1 LF/0b92e5ab0455；案名原字 A213 L2641 · 7 B/1 LF/c98fcb36d06c；有值 {"selected":[{"probe":"P(tty_cdev,0)","data":"&tty_cdev","get":"exact_match","return_":"&tty_cdev.kobj","out":0,"best_before":18446744073709551615,"best_after":0,"range":[5242880,5242880]}],"out":0,"top_return":{"type":"kobj_s *","value":"&tty_cdev.kobj"},"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242880,"hex":"0x500000","major":5,"minor":0},"snapshot":"S2","out_initial":-7}} | T213 L518 · 224 B/1 LF/01c40d91dbab；A 结果 A213 L2642 · 1434 B/1 LF/390011a3c863；B 结果 B213 L2635 · 1436 B/1 LF/6032eb31120d；E216 关系 030 |
| L363 案名/值 31 W04 | D215 L4875 · 2976 B/1 LF/3905751d6bb7 / E215 L4136 · 1712 B/1 LF/e6f86e1caf58；案名原字 A213 L2707 · 7 B/1 LF/fa3e7546ef75；有值 {"selected":[{"probe":"P(Wide,1)","data":"&Wide","get":"exact_match","return_":"&Wide.kobj","out":4,"best_before":18446744073709551615,"best_after":4,"range":[5242878,5242882]}],"out":4,"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242882,"hex":"0x500002","major":5,"minor":2},"snapshot":"S4","out_initial":-7}} | T213 L518 · 224 B/1 LF/01c40d91dbab；A 结果 A213 L2708 · 2290 B/1 LF/8bf4cb1c6c6d；B 结果 B213 L2697 · 2292 B/1 LF/be68276fdc19；E216 关系 031 |
| L363 案名/值 32 W05 | D215 L4876 · 2990 B/1 LF/46ccff708d25 / E215 L4137 · 1726 B/1 LF/7af54f3d524a；案名原字 A213 L2762 · 7 B/1 LF/a214e6867d12；有值 {"selected":[{"probe":"P(Alias,0)","data":"&Alias","get":"exact_match","return_":"&Alias.kobj","out":1,"best_before":18446744073709551615,"best_after":1,"range":[272629767,272629768]}],"out":1,"top_return":{"type":"kobj_s *","value":"&Alias.kobj"},"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":272629768,"hex":"0x10400008","major":260,"minor":8},"snapshot":"S4","out_initial":-7}} | T213 L518 · 224 B/1 LF/01c40d91dbab；A 结果 A213 L2763 · 2213 B/1 LF/b0b535ff92df；B 结果 B213 L2750 · 2215 B/1 LF/b3d5c0538552；E216 关系 032 |
| L363 案名/值 33 W07 | D215 L4877 · 2982 B/1 LF/16e128dc8f98 / E215 L4138 · 1718 B/1 LF/0f352be26a1a；案名原字 A213 L2914 · 7 B/1 LF/3a349fd4cc1e；有值 {"selected":[{"probe":"P(Wide,0)","data":"&Wide","get":"exact_match","return_":"&Wide.kobj","out":0,"best_before":18446744073709551615,"best_after":4,"range":[5242878,5242882]}],"out":0,"top_return":{"type":"kobj_s *","value":"&Wide.kobj"},"entry":{"dev":{"type":"dev_t (unsigned int)","decimal":5242878,"hex":"0x4ffffe","major":4,"minor":1048574},"snapshot":"S4","out_initial":-7}} | T213 L518 · 224 B/1 LF/01c40d91dbab；A 结果 A213 L2915 · 1120 B/1 LF/a7087d60d401；B 结果 B213 L2898 · 1122 B/1 LF/062d3bae8995；E216 关系 033 |
| L363 案名/值 34 W06 | D215 L4878 · 3743 B/1 LF/7566a8e5eaf1 / E215 L4139 · 2476 B/1 LF/f0764805f0cb；案名原字 A213 L2811 · 7 B/1 LF/c5b84072c425；有值 {"selected":[{"probe":"B0","data":"NULL","get":"base_probe","return_":"NULL","out":5242882,"best_before":18446744073709551615,"best_after":18446744073709551614,"range":[1,18446744073709551615]}],"out":5242882,"top_return":{"type":"kobj_s *","value":"NULL"},"examined":[{"pass_":1,"probe":"P(console_cdev,0)","left":false,"right":true,"rank":"NOT_EVALUATED"},{"pass_":1,"probe":"P(tty_cdev,0)","left":false,"right":true,"rank":"NOT_EVALUATED"},{"pass_":1,"probe":"P(Alias,0)","left":true,"right":"NOT_EVALUATED","rank":"NOT_EVALUATED"},{"pass_":1,"probe":"P(Wide,1)","left":false,"right":true,"rank":"NOT_EVALUATED"},{"pass_":1,"probe":"B0","left":false,"right":false,"rank":18446744073709551614},{"pass_":2,"probe":"P(console_cdev,0)","left":false,"right":true,"rank":"NOT_EVALUATED"},{"pass_":2,"probe":"P(tty_cdev,0)","left":false,"right":true,"rank":"NOT_EVALUATED"},{"pass_":2,"probe":"P(Alias,0)","left":true,"right":"NOT_EVALUATED","rank":"NOT_EVALUATED"},{"pass_":2,"probe":"P(Wide,1)","left":false,"right":true,"rank":"NOT_EVALUATED"},{"pass_":2,"probe":"B0","left":false,"right":false,"rank":18446744073709551614}]} | T213 L519 · 405 B/1 LF/7ca6e631ce1b；A 结果 A213 L2812 · 2852 B/1 LF/90757599edb9；B 结果 B213 L2797 · 2854 B/1 LF/9728bb54a619；E216 关系 034 |
| L363 案名/值 35 W08 | D215 L4879 · 2784 B/1 LF/613124767c44 / E215 L4140 · 1519 B/1 LF/b8cbf24dba9a；案名原字 A213 L2947 · 7 B/1 LF/7fba46ff65fe；有值 {"selected":[],"out":-7,"top_return":{"type":"kobj_s *","value":"NULL"},"examined":[{"pass_":1,"probe":"B0","left":true,"right":"NOT_EVALUATED","rank":"NOT_EVALUATED"}]} | T213 L519 · 405 B/1 LF/7ca6e631ce1b；A 结果 A213 L2948 · 686 B/1 LF/a750102909ab；B 结果 B213 L2929 · 688 B/1 LF/b28dba27d9d3；E216 关系 035 |
| L363 案名/值 36 C01 | D215 L4880 · 3231 B/1 LF/0065ad8e51eb / E215 L4141 · 1937 B/1 LF/8336070a3e39；案名原字 A213 L2964 · 7 B/1 LF/b667bea976c0；有值 {"entry":{"obj":"&F","mkdev_args":null,"mkdev_types":null,"count_literal_type":"unsigned int","dev":{"type":"dev_t (unsigned int)","decimal":0,"hex":"0x0","major":0,"minor":0},"count":1,"count_parameter_type":"unsigned int","expression":"WHITEOUT_DEV (int 0)"},"previous_object":{"dev":{"type":"dev_t (unsigned int)","decimal":9437191,"hex":"0x900007","major":9,"minor":7},"count":7},"current_object":{"dev":{"type":"dev_t (unsigned int)","decimal":0,"hex":"0x0","major":0,"minor":0},"count":1},"map_return":"NOT_REACHED","cdev_return":-16} | T213 L523 · 331 B/1 LF/14fd3a82e478；A 结果 A213 L2965 · 676 B/1 LF/354be52a826d；B 结果 B213 L2944 · 678 B/1 LF/b24f40d55240；E216 关系 036 |
| L363 案名/值 37 C02 | D215 L4881 · 3286 B/1 LF/e3adcfa14cf7 / E215 L4142 · 1980 B/1 LF/2e13a675f00b；案名原字 A213 L2974 · 7 B/1 LF/4e0a3be3f049；有值 {"entry":{"obj":"&G","mkdev_args":[8,3],"mkdev_types":["unsigned int","unsigned int"],"count_literal_type":"unsigned int","dev":{"type":"dev_t (unsigned int)","decimal":8388611,"hex":"0x800003","major":8,"minor":3},"count":2,"count_parameter_type":"unsigned int"},"previous_object":{"dev":{"type":"dev_t (unsigned int)","decimal":9437191,"hex":"0x900007","major":9,"minor":7},"count":7},"current_object":{"dev":{"type":"dev_t (unsigned int)","decimal":8388611,"hex":"0x800003","major":8,"minor":3},"count":2},"map_return":-12,"cdev_return":-12,"insertion":[]} | T213 L523 · 331 B/1 LF/14fd3a82e478；A 结果 A213 L2975 · 892 B/1 LF/b487bbc360e3；B 结果 B213 L2952 · 894 B/1 LF/b1510d509796；E216 关系 037 |
| L363 实调 01 hlist_is_singular_node | D215 L4883 · 4559 B/1 LF/e2288323729b / E215 L4150 · 4571 B/1 LF/16b209ab3c0d；实际返回 ["bool",false] | T214 L1165 · 171 B/1 LF/14c8a8887f89；A214 L897–901；B214 L863–867；E216 调用 001 |
| L363 实调 02 hlist_is_singular_node | D215 L4884 · 4561 B/1 LF/ced27419da9e / E215 L4151 · 4573 B/1 LF/a2c594a645b5；实际返回 ["bool",false] | T214 L1166 · 171 B/1 LF/cc3db36fa0ab；A214 L902–906；B214 L868–872；E216 调用 002 |
| L363 实调 03 hlist_is_singular_node | D215 L4885 · 5301 B/1 LF/aee5275fce85 / E215 L4152 · 5313 B/1 LF/2a462e4976cf；实际返回 ["bool",false] | T214 L1167 · 207 B/1 LF/f3454dba2e33；A214 L907–912；B214 L873–878；E216 调用 003 |
| L363 实调 04 hlist_is_singular_node | D215 L4886 · 5301 B/1 LF/cef5e47455e5 / E215 L4153 · 5313 B/1 LF/ee1e0b1215f8；实际返回 ["bool",false] | T214 L1168 · 207 B/1 LF/bb0b9287f732；A214 L913–918；B214 L879–884；E216 调用 004 |
| L363 实调 05 hlist_hdr_is_empty | D215 L4887 · 2790 B/1 LF/12a4717fb450 / E215 L4154 · 2802 B/1 LF/9ef27d9ba59a；实际返回 ["int",0] | T214 L1169 · 102 B/1 LF/38d5e4d3ce87；A214 L919–921；B214 L885–887；E216 调用 005 |
| L363 实调 06 hlist_hdr_is_empty | D215 L4888 · 2800 B/1 LF/441aee00142e / E215 L4155 · 2812 B/1 LF/f9b52f807aa0；实际返回 ["int",1] | T214 L1170 · 104 B/1 LF/8a385e9e9b5c；A214 L922–924；B214 L888–890；E216 调用 006 |
| L363 实调 07 hlist_move_list | D215 L4889 · 9918 B/1 LF/da2b46adb7f5 / E215 L4156 · 9930 B/1 LF/0279329e7cd1；迁移第 29–37 步，其余 56 步另存 | T214 L1171 · 145 B/1 LF/c0c2d472c87e；A214 L925–933；B214 L891–899；E216 调用 007 |
| L363 实调 08 hlist_is_singular_node | D215 L4890 · 4575 B/1 LF/5d77eb2d9af1 / E215 L4157 · 4587 B/1 LF/087795ea9e7a；实际返回 ["bool",false] | T214 L1172 · 171 B/1 LF/8234d5f94c48；A214 L934–938；B214 L900–904；E216 调用 008 |
| L363 实调 09 hlist_is_singular_node | D215 L4891 · 4575 B/1 LF/4a88b230067f / E215 L4158 · 4587 B/1 LF/5ab810e113be；实际返回 ["bool",false] | T214 L1173 · 171 B/1 LF/29a9482a050e；A214 L939–943；B214 L905–909；E216 调用 009 |
| L363 实调 10 hlist_is_singular_node | D215 L4892 · 5301 B/1 LF/00491fb79e30 / E215 L4159 · 5313 B/1 LF/0d7d1b920275；实际返回 ["bool",false] | T214 L1174 · 207 B/1 LF/a9295f0ca3e9；A214 L944–949；B214 L910–915；E216 调用 010 |
| L363 实调 11 hlist_is_singular_node | D215 L4893 · 5301 B/1 LF/9f22edadbbdd / E215 L4160 · 5313 B/1 LF/202926d76dab；实际返回 ["bool",false] | T214 L1175 · 207 B/1 LF/dccf05fe836c；A214 L950–955；B214 L916–921；E216 调用 011 |
| L363 实调 12 hlist_hdr_is_empty | D215 L4894 · 2800 B/1 LF/f1fe37a4e296 / E215 L4161 · 2812 B/1 LF/498d2c24fa4e；实际返回 ["int",1] | T214 L1176 · 104 B/1 LF/3a2e62aaf290；A214 L956–958；B214 L922–924；E216 调用 012 |
| L363 实调 13 hlist_hdr_is_empty | D215 L4895 · 2790 B/1 LF/4044a8b38cef / E215 L4162 · 2802 B/1 LF/4427d903fda8；实际返回 ["int",0] | T214 L1177 · 102 B/1 LF/d2990e5533ba；A214 L959–961；B214 L925–927；E216 调用 013 |
| L363 实调 14 hlist_is_singular_node | D215 L4896 · 5298 B/1 LF/5c094142a4ff / E215 L4163 · 5310 B/1 LF/a8f1d078ed0d；实际返回 ["bool",true] | T214 L1178 · 199 B/1 LF/c23e88b457b8；A214 L965–970；B214 L929–934；E216 调用 014 |
| L363 实调 15 hlist_is_singular_node | D215 L4897 · 5316 B/1 LF/1171dfd2761a / E215 L4164 · 5328 B/1 LF/44ed3696bdd4；实际返回 ["bool",false] | T214 L1179 · 201 B/1 LF/f80a0e6c89dc；A214 L971–976；B214 L935–940；E216 调用 015 |
| L363 操作数 before-J | D215 L4899 · 2790 B/1 LF/12a4717fb450 / E215 L4172 · 2560 B/1 LF/4f91c8d7771f，读值 &C | A214 L919–921 · 443 B/3 LF/5954fbbfa9ae / B214 L885–887 · 464 B/3 LF/f70af96c9d9f；本件 R214-01 第 1 行 |
| L363 操作数 before-K | D215 L4900 · 2800 B/1 LF/441aee00142e / E215 L4173 · 2570 B/1 LF/7f10f656de0d，读值 NULL | A214 L922–924 · 445 B/3 LF/f77dc286604d / B214 L888–890 · 466 B/3 LF/95b906ef43cb；本件 R214-01 第 2 行 |
| L363 操作数 after-J | D215 L4901 · 2800 B/1 LF/f1fe37a4e296 / E215 L4174 · 2570 B/1 LF/c6066ef19bec，读值 NULL | A214 L956–958 · 445 B/3 LF/b444bc33002a / B214 L922–924 · 466 B/3 LF/3b6e64b2bbda；本件 R214-01 第 3 行 |
| L363 操作数 after-K | D215 L4902 · 2790 B/1 LF/4044a8b38cef / E215 L4175 · 2560 B/1 LF/66083be8e49a，读值 &C | A214 L959–961 · 443 B/3 LF/566cbd567f08 / B214 L925–927 · 464 B/3 LF/2f4df1b000b3；本件 R214-01 第 4 行 |
| L363 十二案动作 A214 S3 | D215 L4904 · 10209 B/1 LF/8e8dcc90c0fa 全量 / E215 L4183 · 714 B/1 LF/1106f981ce63 指针和省略层 | A214:654，A214:656-664；E216 动作 001 |
| L363 十二案动作 A214 S4 | D215 L4905 · 10212 B/1 LF/3eb2c20bed9a 全量 / E215 L4184 · 714 B/1 LF/b19e760e4d3d 指针和省略层 | A214:666，A214:668-676；E216 动作 002 |
| L363 十二案动作 A214 S5 | D215 L4906 · 10602 B/1 LF/e0cb3632d628 全量 / E215 L4185 · 719 B/1 LF/5d05ef5cfc7c 指针和省略层 | A214:678，A214:680-689；E216 动作 003 |
| L363 十二案动作 A214 W04 | D215 L4907 · 20457 B/1 LF/47cf614856dc 全量 / E215 L4186 · 822 B/1 LF/e5880a901344 指针和省略层 | A214:756，A214:758-776；E216 动作 004 |
| L363 十二案动作 A214 W06 | D215 L4908 · 20457 B/1 LF/dceacce2c586 全量 / E215 L4187 · 822 B/1 LF/e7eda3246e5b 指针和省略层 | A214:800，A214:802-820；E216 动作 005 |
| L363 十二案动作 A214 W07 | D215 L4909 · 20465 B/1 LF/658bdcc6dcd3 全量 / E215 L4188 · 822 B/1 LF/039bf7496d17 指针和省略层 | A214:822，A214:824-842；E216 动作 006 |
| L363 十二案动作 B214 S3 | D215 L4910 · 10209 B/1 LF/916557ed1bb8 全量 / E215 L4189 · 714 B/1 LF/6429bb31a8d6 指针和省略层 | B214:647，B214:648-656；E216 动作 007 |
| L363 十二案动作 B214 S4 | D215 L4911 · 10212 B/1 LF/1cd1cd0235c7 全量 / E215 L4190 · 714 B/1 LF/a9d59b7c8c5f 指针和省略层 | B214:657，B214:658-666；E216 动作 008 |
| L363 十二案动作 B214 S5 | D215 L4912 · 10602 B/1 LF/ad7b68ce4f48 全量 / E215 L4191 · 719 B/1 LF/83c1b5824194 指针和省略层 | B214:667，B214:668-677；E216 动作 009 |
| L363 十二案动作 B214 W04 | D215 L4913 · 20903 B/1 LF/372c7b9e15bb 全量 / E215 L4192 · 820 B/1 LF/8b419de13a0d 指针和省略层 | B214:735，B214:736-754；E216 动作 010 |
| L363 十二案动作 B214 W06 | D215 L4914 · 20903 B/1 LF/a40068175e94 全量 / E215 L4193 · 820 B/1 LF/af03cc247583 指针和省略层 | B214:775，B214:776-794；E216 动作 011 |
| L363 十二案动作 B214 W07 | D215 L4915 · 20911 B/1 LF/849c35a0d963 全量 / E215 L4194 · 820 B/1 LF/4705849228d6 指针和省略层 | B214:795，B214:796-814；E216 动作 012 |
| L363 U215-01 A W02 | D215 L4919 · 5340 B/1 LF/471036f70b47，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":null,"scan":null,"scan_disposition":"not_called","registration":{"type":"int","value":-22}} | A215 L618 · 1902 B/1 LF/38342f97415e；E216 旧门 001 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 A W04 | D215 L4920 · 6823 B/1 LF/5b661da81a7c，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":{"type":"blk_dev_s *","value":"ERR_PTR(-ENXIO)"},"scan":{"type":"int","value":-6},"scan_disposition":"discarded","registration":{"type":"int","value":-22}} | A215 L683 · 1911 B/1 LF/3b73bf3a510a；E216 旧门 002 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 A W06 | D215 L4921 · 7172 B/1 LF/ed6ed2430e0f，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":{"type":"blk_dev_s *","value":"ERR_PTR(-ENXIO)"},"scan":{"type":"int","value":-6},"scan_disposition":"discarded","registration":{"type":"int","value":-22}} | A215 L756 · 1982 B/1 LF/02b1ca1112ec；E216 旧门 003 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 A W07 | D215 L4922 · 6898 B/1 LF/0d223c88ead1，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":{"type":"blk_dev_s *","value":"&Q"},"scan":{"type":"int","value":0},"scan_disposition":"discarded","registration":{"type":"int","value":-22}} | A215 L800 · 1912 B/1 LF/cdb42428a6fb；E216 旧门 004 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 A C01 | D215 L4923 · 4689 B/1 LF/210d7bd231a1，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"setters":{"type":"void","value":null}} | A215 L971 · 1885 B/1 LF/5ab2fc15fafb；E216 旧门 005 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 A C02 | D215 L4924 · 3840 B/1 LF/174115ebe2ca，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":{"type":"blk_dev_s *","value":"ERR_PTR(-ENXIO)"},"scan":{"type":"int","value":-6},"registration":null,"W02_lookup":null,"W02_scan":null,"W02_registration":{"type":"int","value":-22}} | A215 L994 · 1887 B/1 LF/9fb5025c22a4；E216 旧门 006 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 B W02 | D215 L4925 · 5340 B/1 LF/252ef7a64f6f，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":null,"scan":null,"scan_disposition":"not_called","registration":{"type":"int","value":-22}} | B215 L603 · 1913 B/1 LF/30f2d2ae2797；E216 旧门 007 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 B W04 | D215 L4926 · 6823 B/1 LF/d7156c22c985，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":{"type":"blk_dev_s *","value":"ERR_PTR(-ENXIO)"},"scan":{"type":"int","value":-6},"scan_disposition":"discarded","registration":{"type":"int","value":-22}} | B215 L660 · 1922 B/1 LF/999a6788b9bb；E216 旧门 008 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 B W06 | D215 L4927 · 7172 B/1 LF/739c2e37aa3f，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":{"type":"blk_dev_s *","value":"ERR_PTR(-ENXIO)"},"scan":{"type":"int","value":-6},"scan_disposition":"discarded","registration":{"type":"int","value":-22}} | B215 L725 · 1993 B/1 LF/78b19b3f0653；E216 旧门 009 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 B W07 | D215 L4928 · 6898 B/1 LF/92dea8f51033，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":{"type":"blk_dev_s *","value":"&Q"},"scan":{"type":"int","value":0},"scan_disposition":"discarded","registration":{"type":"int","value":-22}} | B215 L765 · 1923 B/1 LF/94bc0f97c708；E216 旧门 010 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 B C01 | D215 L4929 · 4689 B/1 LF/749a9940df4e，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"setters":{"type":"void","value":null}} | B215 L942 · 1896 B/1 LF/c44acaec4646；E216 旧门 011 列事件组和 W 格，C 案注明无 W 格 |
| L363 U215-01 B C02 | D215 L4930 · 3840 B/1 LF/144718435f93，门本体 D215 L4917 · 868 B/1 LF/694ff0864d25，返回 {"lookup":{"type":"blk_dev_s *","value":"ERR_PTR(-ENXIO)"},"scan":{"type":"int","value":-6},"registration":null,"W02_lookup":null,"W02_scan":null,"W02_registration":{"type":"int","value":-22}} | B215 L962 · 1898 B/1 LF/7d363e26e65f；E216 旧门 012 列事件组和 W 格，C 案注明无 W 格 |

历史作者时点的三项待审见 T215 L363。I215 L138 实际对 R211-02 签闭，AD215 L232 保留同一行，K215 L116–117 保留 R211-02 和 D00-211 的发布标记。

## 适用范围

固定源码只支持本文的普通有效环、一个执行流和约定 API 调用。实际编译、条件选中、翻译单元、装入和运行待证。完整本地 P9 和项目运行均为 NOT_RUN。

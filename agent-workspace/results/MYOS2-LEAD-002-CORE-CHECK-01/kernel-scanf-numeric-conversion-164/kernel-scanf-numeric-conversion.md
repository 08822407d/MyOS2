# 164 内核扫描数值转换与typed目标消费

固定time@a039d9803ade，三专题15行；从vsscanf直接入场。GIVEN、逐式读/条件/局部副作用/参数/返回、typed与外部存储及图边见facts。按固定C源码作有限模型，不调用宿主库；D00=[]，163非数值14行不重做。

## A｜基数/前缀

%i置scanner base=0并fallthrough至%d置is_sign=true。simple_strntoll传递按值base到simple_strntoull，再由fixup通过&base修改该unsigned helper副本。A01宽度门前读0/x/2，基数16且前进2；limit消费2、a后读!停止，rv=2，掩码后cp=4，X=42。A02首0且下一字节1非x，基数8，010为8；A03读9且val>=base，仅0被消费，仍写X=0,N=1。A04%x本身base16，无0x前缀，大写A经c|0x20进入hex分类，写unsigned int 42。停止字符读取和消费分开。scanner base保持0/16，不混入kstrtoull返回码路径。

## B｜显式小宽和符号

B01/B02/B03的fixup先完整读取前缀所需字节，得到cp=2/prefix_chars=2，字段宽非全部辅助读取边界。宽1/2时prefix_chars<max_chars假，cp=startp+max_chars、result=0、rv仍UNINIT且不读取、不请求limit；宽3只给limit一位预算，消费2后旧零后减回绕至18446744073709551615，不再读输入，rv=1并更新next=3。B04宽1遇负号在L3527–3528拒绝，后继4、数值helper、typed槽均未到。B05先跳白，再签名helper减负号预算，limit一位，结果4，负号unsigned64模值18446744073709551612按GIVEN解释-4，next=4包含空白及符号，尾%n写4。B06缓存+在base10数字门L3535拒绝，不移植kstrtoull加号逻辑。skip_atoi保留乘10、加ASCII、减48和fmt后增，短宽不关闭长宽缺口。

## C｜typed目标与%n

hh/h/l/ll/z的qualifier重复比较、H/L转换及取槽写入源线见facts；C01 signed char*写-7，C02 unsigned short*写42，C03 long*写-42，C04 unsigned long long*写42，C05 size_t*写42（val.u有效）。负号unsigned64模值、GIVEN signed解释、目标窄化分账，实际编译转换UNKNOWN。X写后num++，next内部出参确认非NULL后str=next。尾%n优先于输入NUL门，第二个int*写str-buf，不增加num；Wfinal由新转换重置-1，不覆盖前一W。局部结果/next非外部X/N；内部局部退出生命周期结束。

|行|fmt/str|num/槽|X/N|W/Wfinal|next|helper base/prefix|
|---|---|---|---|---|---|---|
|A164_01|4/4|1/2|42/4|-1/-1|4|16/2|
|A164_02|4/3|1/2|8/3|-1/-1|3|8/0|
|A164_03|4/1|1/2|0/1|-1/-1|1|8/0|
|A164_04|4/2|1/2|42/2|-1/-1|2|16/0|
|B164_01|5/1|1/2|0/1|1/-1|1|16/2|
|B164_02|5/2|1/2|0/2|2/-1|2|16/2|
|B164_03|5/3|1/2|2/3|3/-1|3|16/2|
|B164_04|3/0|0/0|99/-777|1/1|UNINIT|—/—|
|B164_05|5/4|1/2|-4/4|2/-1|4|10/0|
|B164_06|2/0|0/0|99/-777|-1/-1|UNINIT|—/—|
|C164_01|6/2|1/2|-7/2|-1/-1|2|10/0|
|C164_02|5/2|1/2|42/2|-1/-1|2|10/0|
|C164_03|5/3|1/2|-42/3|-1/-1|3|10/0|
|C164_04|6/2|1/2|42/2|-1/-1|2|10/0|
|C164_05|5/2|1/2|42/2|-1/-1|2|10/0|

## 账与停止门

实际有限模型1455事件，buf/fmt/ctype读112/350/50，X/N各13标量存储、26槽，内部base/result/next=6/11/13，另有5次skip_atoi推进fmt；13返回1、2返回0，全L3591。skip_spaces/skip_atoi/signed/unsigned/fixup/limit=15/5/9/13/13/11。L76溢出门19次均假，div_u64未调用；B03/B05旧零后减回绕独立记账；_parse_integer/_kstrtoull/kstrtoull仅普通定位。sscanf→vsscanf仅包装定义。读次数不是机器物理加载次数。92/93/94原qualified ID及R92-S01/R93-S03/R94-S01保留，DR-002旧矩阵只线索，DR-002R RETURN/incomplete_delivery、technical_truth NOT_ASSESSED；SN163-NUMERIC仅补本子域，SN163-BINDING仍未知。实际宏/ABI/编译链接/DEBUG/字符集/对象生产/真实运行未认证；完整本地P9、项目C/ASM/脚本、预处理、编译、Graphviz、QEMU/实机及真实I/O NOT_RUN。作者快照actual_G04=PENDING_POST_PUBLICATION、mainline_acceptance=PENDING。

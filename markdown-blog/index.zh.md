# bindeep 实验室

二进制程序分析与漏洞挖掘。我们致力于把二进制还原成能重新编译的源码，以及分析二进制程序的缺陷。

<div class="work-card">
<div class="work-head"><span class="work-name">bindec</span><a class="work-link" href="https://bindeep.cn/">bindeep.cn ↗</a></div>
<p class="work-desc">二进制精准反编译器。产出的是<strong>能直接交给编译器的源码</strong>，而不是需要先修补才能编译的伪代码；我们正在努力让重新编译出来的程序与原程序行为一致。</p>
<p class="work-metrics">在 128 个测试程序上与 IDA Pro 9.1、Ghidra 12.1.4 同场实测，产物原样进 gcc：bindec（1.0.2）128 个全部编译通过（100%），且运行结果与原程序全部一致（100%）；IDA 与 Ghidra 分别是 0 个和 22 个。测试数据集<a href="https://github.com/bindeep-lib/DCB">已开源</a>。</p>
</div>

<div class="work-card">
<div class="work-head"><span class="work-name">vulDetect</span><a class="work-link" href="https://bindeep.cn/#vuln">bindeep.cn ↗</a></div>
<p class="work-desc">二进制漏洞挖掘。不需要源码，也不需要符号表或调试信息——被 strip 过的二进制同样可以分析。产出的是带 CWE 编号与严重等级的静态分析发现，定位到具体的函数与指令地址，附出错代码与反汇编片段。</p>
</div>

我们长期做这件事，也在找愿意一起做的合作方：共同研究、工程实现，或者把 bindec 用进真实的安全评估。

<div class="contact">
<img class="contact-qr" src="images/wechat-qr.jpg" alt="微信二维码" width="150">
<div class="contact-text">
<p><strong>微信公众号</strong></p>
<p><strong>邮箱</strong> <a href="mailto:bindeep01@163.com">bindeep01@163.com</a></p>
<p><strong><a href="https://bindeep.cn/">bindeep.cn</a></strong> binforge · 精准反编译与漏洞分析平台</p>
</div>
</div>

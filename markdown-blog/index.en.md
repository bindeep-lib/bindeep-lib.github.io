# bindeep Lab

Binary program analysis and vulnerability mining. We are dedicated to turning binaries back into source that compiles again, and to analyzing defects in binary programs.

<div class="work-card">
<div class="work-head"><span class="work-name">bindec</span><a class="work-link" href="https://bindeep.cn/">bindeep.cn ↗</a></div>
<p class="work-desc">A precise binary decompiler. What it produces is <strong>source that a compiler accepts directly</strong>, not pseudo-code that has to be patched first; we are working towards making the recompiled program behave exactly like the original.</p>
<p class="work-metrics">Measured head to head against IDA Pro 9.1 and Ghidra 12.1.4 on 128 test programs, feeding the output straight to gcc: bindec 1.0.2 compiled all 128 of them (100%), and every recompiled program behaved like the original (100%). IDA and Ghidra reached 0 and 22. The <a href="https://github.com/bindeep-lib/DCB">test dataset is open source</a>.</p>
</div>

<div class="work-card">
<div class="work-head"><span class="work-name">vulDetect</span><a class="work-link" href="https://bindeep.cn/#vuln">bindeep.cn ↗</a></div>
<p class="work-desc">Binary vulnerability mining. No source code is required, and neither is a symbol table or debug information, so even a stripped binary can be analyzed just as well. What comes out is a set of static analysis findings, each with a CWE identifier and a severity level, located down to the function and the instruction address, and accompanied by the offending code and the disassembly.</p>
</div>

We have been doing this for a while, and we are looking for people who want to do it with us: joint research, engineering work, or putting bindec to use in real security assessments.

<div class="contact">
<img class="contact-qr" src="images/wechat-qr.jpg" alt="WeChat QR code" width="150">
<div class="contact-text">
<p><strong>WeChat Official Account</strong></p>
<p><strong>Email</strong> <a href="mailto:bindeep01@163.com">bindeep01@163.com</a></p>
<p><strong><a href="https://bindeep.cn/">bindeep.cn</a></strong> binforge · precise decompilation and vulnerability analysis platform</p>
</div>
</div>

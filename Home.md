# ASC x86-64
## References to general purpose registers:
--> asc_ssv_qword()

--> ptrace()

### asc_ssv_qword()

* ssv/qword.c

`long asc_ssv_qword(ssv_t const *z, long q)
39	{
40	    mp_bitcnt_t const L = ULONG_MAX;
41	    __mpz_struct const *Z;`

* ssv/pc.c

`#include <errno.h>
11	#include <asc.h>
12	
13	long asc_ssv_pc(ssv_t const *x)
14	{
15	    assert(x);
16	
17	    return asc_ssv_qword(x, RIP);
18	}`

* main.c

`
401	     * Our return code should be placed in RAX.
402	     */
403	
404	    long rdi = asc_ssv_qword(y, RDI);
405	    long rsi = asc_ssv_qword(y, RSI);
406	    long rdx = asc_ssv_qword(y, RDX);
407	#if 0
408	    error(0, 0, "RDI = %ld RSI = %lx RDX = %ld", rdi, rsi, rdx);`

* asc.h

`
52	int asc_poke_region(struct iovec *local, struct iovec *remote, pid_t pid);
53	ssv_t *asc_ssv_bind(ssv_t *x, pid_t pid);
54	long asc_ssv_qword(ssv_t const *x, long i);`
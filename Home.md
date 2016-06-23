# ASC x86-64
## References to general purpose registers:
--> asc_ssv_qword()

--> ptrace()

### asc_ssv_qword()

* ssv/qword.c (function definition here)

```C
/* returns limb in sparse state vector z given its offset q
 * z: sparse state vector representation
 * q: offset of limb
 * mp_bitcnt_t: counts of bits of a multi-precision number 
 * mp_limb_t: a limb means the part of a multi-precision number that fits in a single machine word
 * mp_size_t: counts of limbs of a multi-precision number
 * mp_bitcnt_t mpz_scan1 (const mpz_t op, mp_bitcnt_t starting_bit): Scan op, starting from bit starting_bit, towards more
 *             significant bits, until the first 1 bit is found. Return the index of the found bit.
 * mp_limb_t mpz_getlimbn (const mpz_t op, mp_size_t n): return word/limb number n from op
 */
long asc_ssv_qword(ssv_t const *z, long q)
{
    mp_bitcnt_t const L = ULONG_MAX;
    __mpz_struct const *Z;
    mp_bitcnt_t k, l, lo; 
    int i;

    /* Z: mpz struct to hold the dense representation of the i'th subregion of sparse state vector z 
     * lo: starting address of the i'th subregion of sparse state vector z
     */
    for (i = 0; i < z->N; i++) {
        lo = (mp_bitcnt_t) z->sub[i].iov.iov_base;
        Z = z->sub[i].z;

        for (l = mpz_scan1(Z, 0); l < L; l = mpz_scan1(Z, l + 1)) {
            k = l + lo * 8;                

            if (k / 64 == (mp_bitcnt_t) q) {
                return mpz_getlimbn(Z, l / 64);
            }
        }
    }

    return 0;
}
```

* ssv/pc.c

```C
#include <errno.h>
/* return the pc value stored in RIP register */

11	#include <asc.h>
12
13	long asc_ssv_pc(ssv_t const *x)
14	{
15	    assert(x);
16
17	    return asc_ssv_qword(x, RIP);
        }
```

* main.c

```C
401	    /* Our return code should be placed in RAX.
402	     */
403	
404	    long rdi = asc_ssv_qword(y, RDI);
405	    long rsi = asc_ssv_qword(y, RSI);
406	    long rdx = asc_ssv_qword(y, RDX);
407	#if 0
408	    error(0, 0, "RDI = %ld RSI = %lx RDX = %ld", rdi, rsi, rdx);
```


### ptrace()

* ptrace/pc.c

```C
#include <sys/ptrace.h>
/* ptrace(PTRACE_PEEKUSER, pid_t pid, void *addr, void *data): 
 *        Read a word at offset addr in the tracee's USER area, which
 *        holds the registers and other information about the process
 *        (see <sys/user.h>).  The word is returned as the result of the
 *        ptrace() call.  Typically, the offset must be word-aligned,
 *        though this might vary by architecture.
 */

11	#include <linux/ptrace.h>
12	#include <asc.h>
13	
14	long asc_ptrace_pc(pid_t pid)
15	{
16	    long nr;
17	
18	    nr = ptrace(PTRACE_PEEKUSER, pid, 8 * RIP, 0);
19	
20	    if (errno)
21	        return -errno;
22	
23	    return nr;
24	}
``` 

* ptrace/syscall.c

```C
#endif
21	
22	    int nr;
23	
24	    nr = ptrace(PTRACE_PEEKUSER, pid, 8 * ORIG_RAX, 0);
25	
26	    if (errno) {
27	        printk("ptrace peekuser");
```

* ptrace/determinize.c
```C
#include <asc.h>
11	
12	int asc_ptrace_determinize(pid_t pid)
13	{
14	    uint64_t rsp, qword, addr, argp, envp, auxp, randp, key, value = 0;
15	    int i;
16	
17	    rsp = ptrace(PTRACE_PEEKUSER, pid, 8 * RSP, 0);
18	
19	    if (errno) {
```
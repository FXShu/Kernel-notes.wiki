## iwpriv
`MTK-openwrt` Wi-Fi interface configuration management
### Important structure
<details><summary>iwprivargs</summary>
<p>

```c
typedef struct iw_priv_args iwprivargs;
struct iw_priv_args {
    __u32 cmd; /* Number of the ioctl to issue */
    __u16 set_args; /* Type and number of args */
    __u16 get_args; /* Type and number of args */
    char name[IFNAMSIZ] /* Name of the extension */
}
```
</p></details>

<details><summary>iwreq</summary>
<p>

```c 
struct iwreq {
    union {
        char ifrn_name[IFNAMSIZ]; 
    } ifr_ifrn;

    union {
        char name[IFNAMSIZ];
        struct iw_point essid; /* Extended network name */
        struct iw_param nwid /* network id (or domain - the call) */
        struct iw_freq freq; /* frequency or channel : 
                              * 0-1000 = channel
                              * > 1000 = frequency in Hz
                              */
        struct iw_param sens; /* signal level threshold */
        struct iw_param bitrate; /* default bit rate */
        struct iw_param txpower; /* default transmit power */
        struct iw_param rts; /* RTS threshold */
        struct iw_param frag; /* fragmentation threshold */
        __u32 mode /* operation mode */
        struct iw_point encoding; /* Encoding stuff : tokens */
        struct iw_param power; /* PM duration/timeout */
        struct sockaddr ap_addr; /* Access point address */
        struct iw_point data; /* other large parameters */
    } u;
}
```
```c
struct iw_param {
    __s32 value; /* The value of the parameter itself */
    __u8 fixed; /* Hardware should not use auto select */
    __u8 disabled; /* Disable the feature */
    __u16 flags /* Various specific flags (if any) */
}
```
```c
struct iw_point {
    caddr_t pointer; /* pointer to the data (in userspace) */
    __u16 length; /* number of fields or size in bytes */
    __u16 flags /* Optional params */
}
```
</p></details>

### Source Code Analysis
<details><summary>iw_get_priv_info</summary>
<p>

```c
int iw_get_priv_info(int skfd, const char *ifname, iwprivargs **ppriv) {
  struct iwreq      wrq;
  iwprivargs *      priv = NULL;    /* Not allocated yet */
  int           maxpriv = 16;   /* Minimum for compatibility WE<13 */
  iwprivargs *      newpriv;

  /* Some driver may return a very large number of ioctls. Some
   * others a very small number. We now use a dynamic allocation
   * of the array to satisfy everybody. Of course, as we don't know
   * in advance the size of the array, we try various increasing
   * sizes. Jean II */
  do {
    /* (Re)allocate the buffer */
    newpriv = realloc(priv, maxpriv * sizeof(priv[0]));
    if(newpriv == NULL) {
      fprintf(stderr, "%s: Allocation failed\n", __FUNCTION__);
      break;
    }
    priv = newpriv;

    /* Ask the driver if it's large enough */
    wrq.u.data.pointer = (caddr_t) priv;
    wrq.u.data.length = maxpriv;
    wrq.u.data.flags = 0;
    if(iw_get_ext(skfd, ifname, SIOCGIWPRIV, &wrq) >= 0) {
      /* Success. Pass the buffer by pointer */
      *ppriv = priv;
      /* Return the number of ioctls */
      return(wrq.u.data.length);
    }

    /* Only E2BIG means the buffer was too small, abort on other errors */
    if(errno != E2BIG) {
      /* Most likely "not supported". Don't barf. */
      break;
    }

    /* Failed. We probably need a bigger buffer. Check if the kernel
     * gave us any hints. */
    if(wrq.u.data.length > maxpriv)
      maxpriv = wrq.u.data.length;
    else
      maxpriv *= 2;
  } while(maxpriv < 1000);

  /* Cleanup */
  if(priv)
    free(priv);
  *ppriv = NULL;

  return(-1);
}
```
</p></details>


### Tips
* `caddr_t` is a traditional `BSD` type, equal to `void *`
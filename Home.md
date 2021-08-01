## Kernel-notes
Reading Experience of Linux Kernel

### Architecture Of Kernel
<table>
    <colgroup>
        <col style="background-color: #0f0">
        <col span="2">
    </colgroup>
    <tr>
        <td align="center" colspan="5" bgcolor=#800000>System Call Interface</td>
    </tr>
    <tr>
        <td align="center" colspan="3">I/O subsystem</td>
        <td align="center" colspan="1">Process Management (PM)</td>
        <td align="center" colspan="1">Memory Management (MM)</td>
    </tr>
    <tr>
        <td align="center" colspan="3">Virtual File System (VFS)</td>
        <td align="center" rowspan="2">Virtual Memory</td>
        <td align="center" rowspan="2">Signal Handling</td>
    </tr>
    <tr>
        <td align="center">Terminals</td>
        <td align="center">Sockets</td>
        <td align="center">File systems</td>
    </tr>
    <tr>
        <td align="center"  colspan="1" rowspan="4">Line Discipline</td>
        <td align="center"  colspan="1">Netfiter/Nftables</td>
        <td align="center"  colspan="1" rowspan="2">Generic block layer</td>
        <td align="center"  colspan="1"></td>
        <td align="center"  colspan="1"></td>
    </tr>
    <tr>
        <td align="center"  colspan="1" rowspan="2"><a href=https://github.com/FXShu/Kernel-notes/wiki/Linux-Network-Stack>Network Stack</a></td>
        <td align="center"  colspan="1" rowspan="2">Paging page replacement</td>
        <td align="center"  colspan="1" rowspan="2">Process/thread creation & termination</td>
    </tr>
    <tr>
        <td align="center"  colspan="1" rowspan="2">I/O Scheduler</td>
    </tr>
    <tr>
        <td align="center"  colspan="1" rowspan="1">Packet Scheduler</td>
        <td align="center"  colspan="1" rowspan="1"></td>
        <td align="center"  colspan="1" rowspan="1"></td>
    </tr>
    <tr>
        <td align="center"  colspan="1">Character device drivers</td>
        <td align="center"  colspan="1"><a href=https://github.com/FXShu/Kernel-notes/wiki/MTK-Wi-Fi-Driver>Network device drivers</a></td>
        <td align="center"  colspan="1">Block device drivers</td>
        <td align="center"  colspan="1">Page Cache</td>
        <td align="center"  colspan="1">Process Scheduler</td>
    </tr>


</table>

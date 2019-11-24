Welcome to the near-lab wiki!
'''bash
Last login: Sat Nov 23 21:35:20 on ttys000
(base) Chriss-MBP-3:~ chrisrafiaa$ ssh rafchr@ps395560.dreamhostps.com -p 8764
rafchr@ps395560.dreamhostps.com's password: 
Welcome to Ubuntu 14.04.6 LTS (GNU/Linux 4.9.165-0409165-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Sat Nov 23 22:19:16 EST 2019

  System load:  2.4              Processes:            1070
  Usage of /:   2.5% of 1.67TB   Users logged in:      2
  Memory usage: 29%              IP address for bond0: 172.16.67.230
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

1 update can be installed immediately.
0 of these updates are security updates.
To see these additional updates run: apt list --upgradable

Your Hardware Enablement Stack (HWE) is supported until April 2019.
*** System restart required ***
Last login: Sat Nov 23 21:33:16 2019 from localhost
rafchr@cicus03:~$ cd /data/near
rafchr@cicus03:/data/near$ cd chris/studies/cfowler_data/MINC/MINC_t2
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2$ ls
WTxWT_t2
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2$ cd WTxWT_t2/
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ ls
cfo_cihr_rodentad_r119_t2_v2_20180514_131818_196609e1_mri.mnc
cfo_cihr_rodentad_r120_t2_20180514_134125_196609e1_mri.mnc
cfo_cihr_rodentad_r121_t2_20180514_150136_196609e1_mri.mnc
cfo_cihr_rodentad_r122_t2_20180514_171332_196609e1_mri.mnc
cfo_cihr_rodentad_r123_t2_20180514_181910_196609e1_mri.mnc
cfo_cihr_rodentad_r124_t2_20180515_114503_196609e1_mri.mnc
cfo_cihr_rodentad_r125_t2_20180515_121611_196609e1_mri.mnc
cfo_cihr_rodentad_r126_t2_20180515_133638_196609e1_mri.mnc
cfo_cihr_rodentad_r127_t2_20180515_150452_196609e1_mri.mnc
cfo_cihr_rodentad_r128_t2_20180515_170813_196609e1_mri.mnc
cfo_cihr_rodentad_r135_t2_20180516_142748_196609e1_mri.mnc
cfo_cihr_rodentad_r136_t2_20180516_162142_196609e1_mri.mnc
cfo_cihr_rodentad_r137_t2_20180516_165919_196609e1_mri.mnc
jne_cihr_rodentad_r134_t2_20180403_131006_196609e1_mri.mnc
jne_cihr_rodentad_r32_t2_20180403_142352_196609e1_mri.mnc
jne_cihr_rodentad_r33_t2_20180403_153837_196609e1_mri.mnc
jne_cihr_rodentad_r34_t2_20180403_165208_196609e1_mri.mnc
jne_cihr_rodentad_r35_t2_20180404_122210_196609e1_mri.mnc
jne_cihr_rodentad_r36_t2_20180404_133119_196609e1_mri.mnc
jne_cihr_rodentad_r37_t2_20180408_091355_196609e1_mri.mnc
jne_cihr_rodentad_r38_t2_20180408_093107_196609e1_mri.mnc
jne_cihr_rodentad_r39_t2_20180408_103246_196609e1_mri.mnc
jne_cihr_rodentad_r40_t2_20180408_115459_196609e1_mri.mnc
jne_cihr_rodentad_r41_t2_20180408_130609_196609e1_mri.mnc
jne_cihr_rodentad_r42_t2_20180408_141217_196609e1_mri.mnc
jne_cihr_rodentad_r43_t2_20180408_151827_196609e1_mri.mnc
jne_cihr_rodentad_r44_t2_20180407_103624_196609e1_mri.mnc
jne_cihr_rodentad_r45_t2_20180407_110554_196609e1_mri.mnc
jne_cihr_rodentad_r46_t2_20180404_110547_196609e1_mri.mnc
jne_cihr_rodentad_r60_t2_20180403_115130_196609e1_mri.mnc
logs
preprocessed_minc
rat-preprocessing-v3.sh
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ cd preprocessed_minc/
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2/preprocessed_minc$ ls
cfo_cihr_rodentad_r119_t2_v2_20180514_131818_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r120_t2_20180514_134125_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r121_t2_20180514_150136_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r122_t2_20180514_171332_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r123_t2_20180514_181910_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r124_t2_20180515_114503_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r125_t2_20180515_121611_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r126_t2_20180515_133638_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r127_t2_20180515_150452_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r128_t2_20180515_170813_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r135_t2_20180516_142748_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r136_t2_20180516_162142_196609e1_mri_preproc.mnc
cfo_cihr_rodentad_r137_t2_20180516_165919_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r134_t2_20180403_131006_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r32_t2_20180403_142352_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r33_t2_20180403_153837_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r34_t2_20180403_165208_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r35_t2_20180404_122210_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r36_t2_20180404_133119_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r37_t2_20180408_091355_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r38_t2_20180408_093107_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r39_t2_20180408_103246_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r40_t2_20180408_115459_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r41_t2_20180408_130609_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r42_t2_20180408_141217_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r43_t2_20180408_151827_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r44_t2_20180407_103624_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r45_t2_20180407_110554_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r46_t2_20180404_110547_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r60_t2_20180403_115130_196609e1_mri_preproc.mnc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2/preprocessed_minc$ cd ../
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ ;s
-bash: syntax error near unexpected token `;'
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ ls
cfo_cihr_rodentad_r119_t2_v2_20180514_131818_196609e1_mri.mnc
cfo_cihr_rodentad_r120_t2_20180514_134125_196609e1_mri.mnc
cfo_cihr_rodentad_r121_t2_20180514_150136_196609e1_mri.mnc
cfo_cihr_rodentad_r122_t2_20180514_171332_196609e1_mri.mnc
cfo_cihr_rodentad_r123_t2_20180514_181910_196609e1_mri.mnc
cfo_cihr_rodentad_r124_t2_20180515_114503_196609e1_mri.mnc
cfo_cihr_rodentad_r125_t2_20180515_121611_196609e1_mri.mnc
cfo_cihr_rodentad_r126_t2_20180515_133638_196609e1_mri.mnc
cfo_cihr_rodentad_r127_t2_20180515_150452_196609e1_mri.mnc
cfo_cihr_rodentad_r128_t2_20180515_170813_196609e1_mri.mnc
cfo_cihr_rodentad_r135_t2_20180516_142748_196609e1_mri.mnc
cfo_cihr_rodentad_r136_t2_20180516_162142_196609e1_mri.mnc
cfo_cihr_rodentad_r137_t2_20180516_165919_196609e1_mri.mnc
jne_cihr_rodentad_r134_t2_20180403_131006_196609e1_mri.mnc
jne_cihr_rodentad_r32_t2_20180403_142352_196609e1_mri.mnc
jne_cihr_rodentad_r33_t2_20180403_153837_196609e1_mri.mnc
jne_cihr_rodentad_r34_t2_20180403_165208_196609e1_mri.mnc
jne_cihr_rodentad_r35_t2_20180404_122210_196609e1_mri.mnc
jne_cihr_rodentad_r36_t2_20180404_133119_196609e1_mri.mnc
jne_cihr_rodentad_r37_t2_20180408_091355_196609e1_mri.mnc
jne_cihr_rodentad_r38_t2_20180408_093107_196609e1_mri.mnc
jne_cihr_rodentad_r39_t2_20180408_103246_196609e1_mri.mnc
jne_cihr_rodentad_r40_t2_20180408_115459_196609e1_mri.mnc
jne_cihr_rodentad_r41_t2_20180408_130609_196609e1_mri.mnc
jne_cihr_rodentad_r42_t2_20180408_141217_196609e1_mri.mnc
jne_cihr_rodentad_r43_t2_20180408_151827_196609e1_mri.mnc
jne_cihr_rodentad_r44_t2_20180407_103624_196609e1_mri.mnc
jne_cihr_rodentad_r45_t2_20180407_110554_196609e1_mri.mnc
jne_cihr_rodentad_r46_t2_20180404_110547_196609e1_mri.mnc
jne_cihr_rodentad_r60_t2_20180403_115130_196609e1_mri.mnc
logs
preprocessed_minc
rat-preprocessing-v3.sh
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ mv ./*.mnc ./unprocessed_minc
mv: target ‘./unprocessed_minc’ is not a directory
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ mkdir unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ mv ./*.mnc ./unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ ls
logs  preprocessed_minc  rat-preprocessing-v3.sh  unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t2/WTxWT_t2$ cd ../../MINC_t1/WTxWT_t1/
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t1/WTxWT_t1$ ls
jne_cfo_cihr_r41_t1_20170925_132808_196609e1_mri.mnc
jne_cfo_cihr_rat39_t1_20170925_105928_196609e1_mri.mnc
jne_cfo_cihr_rat40_20170925_121136_196609e1_mri.mnc
jne_cihr_rodentad_r119_t1_20171128_084924_196609e1_mri.mnc
jne_cihr_rodentad_r120_t1_20171128_085629_196609e1_mri.mnc
jne_cihr_rodentad_r121_t1_20171128_100918_196609e1_mri.mnc
jne_cihr_rodentad_r122_t1_20171128_111837_196609e1_mri.mnc
jne_cihr_rodentad_r123_t1_20171127_084142_196609e1_mri.mnc
jne_cihr_rodentad_r124_t1_20171127_085922_196609e1_mri.mnc
jne_cihr_rodentad_r125_t1_20171127_100027_196609e1_mri.mnc
jne_cihr_rodentad_r126_t1_20171127_110841_196609e1_mri.mnc
jne_cihr_rodentad_r127_t1_20171127_121810_196609e1_mri.mnc
jne_cihr_rodentad_r128_t1_20171127_132137_196609e1_mri.mnc
jne_cihr_rodentad_r135_t1_20171127_142136_196609e1_mri.mnc
jne_cihr_rodentad_r136_t1_20171127_152700_196609e1_mri.mnc
jne_cihr_rodentad_r137_t1_20171127_163108_196609e1_mri.mnc
jne_cihr_rodentad_r32_t1_20170926_110123_196609e1_mri.mnc
jne_cihr_rodentad_r33_t1_20170926_115647_196609e1_mri.mnc
jne_cihr_rodentad_r34_t1_20171011_114904_196609e1_mri.mnc
jne_cihr_rodentad_r35_t1_20170926_131446_196609e1_mri.mnc
jne_cihr_rodentad_r36_t1_20170926_141439_196609e1_mri.mnc
jne_cihr_rodentad_r37_t1_20170922_113057_196609e1_mri.mnc
jne_cihr_rodentad_r38_t1_20170922_130238_196609e1_mri.mnc
jne_cihr_rodentad_r42_t1_20170925_143801_196609e1_mri.mnc
jne_cihr_rodentad_r43_t1_20170925_154412_196609e1_mri.mnc
jne_cihr_rodentad_r44_t1_20170921_142519_262145e1_mri.mnc
jne_cihr_rodentad_r45_t1_20170921_160435_720897e1_mri.mnc
jne_cihr_rodentad_r46_20170925_170453_196609e1_mri.mnc
jne_cihr_rodentad_r60_t1_20170926_152611_196609e1_mri.mnc
jne_cihr_rodntad_r134_t1_20170926_163940_196609e1_mri.mnc
logs
preprocessed_minc
rat-preprocessing-v3.sh
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t1/WTxWT_t1$ mkdir unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t1/WTxWT_t1$ mv ./*.mnc ./unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t1/WTxWT_t1$ ls
logs  preprocessed_minc  rat-preprocessing-v3.sh  unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t1/WTxWT_t1$ cd ../../MINC_t3/WTxWT_t3/
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t3/WTxWT_t3$ mkdir unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t3/WTxWT_t3$ mv ./*.mnc ./unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t3/WTxWT_t3$ ls
logs  preprocessed_minc  rat-preprocessing-v3.sh  unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t3/WTxWT_t3$ cd ../../MINC_t4/WTxWT_t4/
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4/WTxWT_t4$ mkdir unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4/WTxWT_t4$ mv ./*.mnc ./unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4/WTxWT_t4$ ls
logs  preprocessed_minc  rat-preprocessing-v3.sh  unprocessed_minc
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4/WTxWT_t4$ cd logs/
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4/WTxWT_t4/logs$ ls
rat-preproc.o3192637.1   rat-preproc.o3192637.2  rat-preproc.o3192637.5  rat-preproc.o3192637.8
rat-preproc.o3192637.10  rat-preproc.o3192637.3  rat-preproc.o3192637.6  rat-preproc.o3192637.9
rat-preproc.o3192637.11  rat-preproc.o3192637.4  rat-preproc.o3192637.7
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4/WTxWT_t4/logs$ vim rat-preproc.o3192637.1
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4/WTxWT_t4/logs$ cd ..
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4/WTxWT_t4$ cd ..
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC/MINC_t4$ cd ..
rafchr@cicus03:/data/near/chris/studies/cfowler_data/MINC$ cd ..
rafchr@cicus03:/data/near/chris/studies/cfowler_data$ logout
Connection to ps395560.dreamhostps.com closed.
(base) Chriss-MBP-3:~ chrisrafiaa$ scp -r -P 8764 rafchr@ps395560.dreamhostps.com:/data/near/chris/studies/cfowler_data/MINC/ ~/Desktop
rafchr@ps395560.dreamhostps.com's password: 
jne_cihr_rodentad_r120_t1_20171128_085629_196609e1_mri_preproc.mnc            100%   13MB   3.5MB/s   00:03    
jne_cihr_rodentad_r126_t1_20171127_110841_196609e1_mri_preproc.mnc            100%   14MB   2.8MB/s   00:05    
jne_cihr_rodentad_r42_t1_20170925_143801_196609e1_mri_preproc.mnc             100%   13MB   3.1MB/s   00:04    
jne_cfo_cihr_r41_t1_20170925_132808_196609e1_mri_preproc.mnc                  100%   13MB   2.3MB/s   00:05    
jne_cihr_rodentad_r45_t1_20170921_160435_720897e1_mri_preproc.mnc             100%   13MB   1.7MB/s   00:08    
jne_cihr_rodntad_r134_t1_20170926_163940_196609e1_mri_preproc.mnc             100%   13MB   1.6MB/s   00:07    
jne_cfo_cihr_rat40_20170925_121136_196609e1_mri_preproc.mnc                   100%   13MB   3.1MB/s   00:04    
jne_cihr_rodentad_r35_t1_20170926_131446_196609e1_mri_preproc.mnc             100%   23MB   2.5MB/s   00:09    
jne_cihr_rodentad_r128_t1_20171127_132137_196609e1_mri_preproc.mnc            100%   14MB   1.4MB/s   00:09    
jne_cihr_rodentad_r33_t1_20170926_115647_196609e1_mri_preproc.mnc             100%   13MB   2.7MB/s   00:04    
jne_cihr_rodentad_r122_t1_20171128_111837_196609e1_mri_preproc.mnc            100%   13MB   2.5MB/s   00:05    
jne_cihr_rodentad_r32_t1_20170926_110123_196609e1_mri_preproc.mnc             100%   14MB   2.0MB/s   00:06    
jne_cihr_rodentad_r119_t1_20171128_084924_196609e1_mri_preproc.mnc            100%   13MB   1.9MB/s   00:06    
jne_cihr_rodentad_r123_t1_20171127_084142_196609e1_mri_preproc.mnc            100%   13MB   2.6MB/s   00:04    
jne_cihr_rodentad_r44_t1_20170921_142519_262145e1_mri_preproc.mnc             100%   14MB   3.7MB/s   00:03    
jne_cihr_rodentad_r135_t1_20171127_142136_196609e1_mri_preproc.mnc            100%   23MB   2.3MB/s   00:10    
jne_cihr_rodentad_r34_t1_20171011_114904_196609e1_mri_preproc.mnc             100%   13MB   2.5MB/s   00:05    
jne_cihr_rodentad_r121_t1_20171128_100918_196609e1_mri_preproc.mnc            100%   13MB   2.1MB/s   00:06    
jne_cihr_rodentad_r46_20170925_170453_196609e1_mri_preproc.mnc                100%   14MB   3.8MB/s   00:03    
jne_cihr_rodentad_r36_t1_20170926_141439_196609e1_mri_preproc.mnc             100%   14MB   4.3MB/s   00:03    
jne_cihr_rodentad_r37_t1_20170922_113057_196609e1_mri_preproc.mnc             100%   13MB   4.3MB/s   00:03    
jne_cihr_rodentad_r60_t1_20170926_152611_196609e1_mri_preproc.mnc             100%   13MB   3.6MB/s   00:03    
jne_cihr_rodentad_r127_t1_20171127_121810_196609e1_mri_preproc.mnc            100%   23MB   3.6MB/s   00:06    
jne_cfo_cihr_rat39_t1_20170925_105928_196609e1_mri_preproc.mnc                100%   12MB   3.5MB/s   00:03    
jne_cihr_rodentad_r124_t1_20171127_085922_196609e1_mri_preproc.mnc            100%   23MB   4.2MB/s   00:05    
jne_cihr_rodentad_r137_t1_20171127_163108_196609e1_mri_preproc.mnc            100%   23MB   4.2MB/s   00:05    
jne_cihr_rodentad_r136_t1_20171127_152700_196609e1_mri_preproc.mnc            100%   14MB   3.2MB/s   00:04    
jne_cihr_rodentad_r43_t1_20170925_154412_196609e1_mri_preproc.mnc             100%   13MB   3.1MB/s   00:04    
jne_cihr_rodentad_r38_t1_20170922_130238_196609e1_mri_preproc.mnc             100%   13MB   3.5MB/s   00:03    
jne_cihr_rodentad_r125_t1_20171127_100027_196609e1_mri_preproc.mnc            100%   14MB   3.8MB/s   00:03    
rat-preproc.0                                                                 100% 5078    62.2KB/s   00:00    
rat-preproc.array                                                             100%   10KB 133.0KB/s   00:00    
rat-preproc.o3192634.6                                                        100%  750KB   1.9MB/s   00:00    
rat-preproc.o3192634.21                                                       100%  774KB   2.1MB/s   00:00    
rat-preproc.o3192634.19                                                       100%  771KB   2.6MB/s   00:00    
rat-preproc.o3192634.13                                                       100%  773KB   2.5MB/s   00:00    
rat-preproc.o3192634.14                                                       100%  732KB   2.6MB/s   00:00    
rat-preproc.o3192634.26                                                       100%  740KB   2.6MB/s   00:00    
rat-preproc.o3192634.1                                                        100%  712KB   2.5MB/s   00:00    
rat-preproc.o3192634.5                                                        100%  745KB   2.6MB/s   00:00    
rat-preproc.o3192634.22                                                       100%  744KB   2.6MB/s   00:00    
rat-preproc.o3192634.28                                                       100%  750KB   2.8MB/s   00:00    
rat-preproc.o3192634.10                                                       100%  782KB   2.9MB/s   00:00    
rat-preproc.o3192634.17                                                       100%  764KB   2.8MB/s   00:00    
rat-preproc.o3192634.25                                                       100%  770KB   3.0MB/s   00:00    
rat-preproc.o3192634.2                                                        100%  723KB   2.8MB/s   00:00    
rat-preproc.o3192634.8                                                        100%  742KB   2.8MB/s   00:00    
rat-preproc.o3192634.15                                                       100%  774KB   2.7MB/s   00:00    
rat-preproc.o3192634.27                                                       100%  732KB   2.7MB/s   00:00    
rat-preproc.o3192634.20                                                       100%  749KB   2.8MB/s   00:00    
rat-preproc.o3192634.12                                                       100%  737KB   3.0MB/s   00:00    
rat-preproc.o3192634.18                                                       100%  736KB   3.1MB/s   00:00    
rat-preproc.o3192634.7                                                        100%  750KB   2.9MB/s   00:00    
rat-preproc.o3192634.9                                                        100%  742KB   3.3MB/s   00:00    
rat-preproc.o3192634.3                                                        100%  706KB   3.1MB/s   00:00    
rat-preproc.o3192634.16                                                       100%  747KB   2.9MB/s   00:00    
rat-preproc.o3192634.24                                                       100%  745KB   1.5MB/s   00:00    
rat-preproc.o3192634.29                                                       100%  774KB   2.7MB/s   00:00    
rat-preproc.o3192634.23                                                       100%  768KB   2.4MB/s   00:00    
rat-preproc.o3192634.11                                                       100%  762KB   3.1MB/s   00:00    
rat-preproc.o3192634.30                                                       100%  739KB   2.8MB/s   00:00    
rat-preproc.o3192634.4                                                        100%  747KB   2.9MB/s   00:00    
rat-preprocessing-v3.sh                                                       100% 4021    57.3KB/s   00:00    
jne_cihr_rodentad_r36_t1_20170926_141439_196609e1_mri.mnc                     100%   13MB   4.8MB/s   00:02    
jne_cihr_rodentad_r125_t1_20171127_100027_196609e1_mri.mnc                    100%   13MB   3.9MB/s   00:03    
jne_cihr_rodentad_r37_t1_20170922_113057_196609e1_mri.mnc                     100%   12MB   4.3MB/s   00:02    
jne_cihr_rodentad_r42_t1_20170925_143801_196609e1_mri.mnc                     100%   13MB   4.5MB/s   00:02    
jne_cihr_rodentad_r137_t1_20171127_163108_196609e1_mri.mnc                    100%   13MB   4.6MB/s   00:02    
jne_cihr_rodentad_r126_t1_20171127_110841_196609e1_mri.mnc                    100%   13MB   5.0MB/s   00:02    
jne_cfo_cihr_rat39_t1_20170925_105928_196609e1_mri.mnc                        100%   13MB   4.3MB/s   00:02    
jne_cihr_rodentad_r121_t1_20171128_100918_196609e1_mri.mnc                    100%   12MB   2.1MB/s   00:05    
jne_cihr_rodentad_r124_t1_20171127_085922_196609e1_mri.mnc                    100%   13MB   3.4MB/s   00:03    
jne_cihr_rodentad_r45_t1_20170921_160435_720897e1_mri.mnc                     100%   12MB   4.7MB/s   00:02    
jne_cihr_rodentad_r33_t1_20170926_115647_196609e1_mri.mnc                     100%   13MB   4.9MB/s   00:02    
jne_cihr_rodentad_r60_t1_20170926_152611_196609e1_mri.mnc                     100%   12MB   4.9MB/s   00:02    
jne_cihr_rodentad_r34_t1_20171011_114904_196609e1_mri.mnc                     100%   13MB   2.3MB/s   00:05    
jne_cihr_rodentad_r136_t1_20171127_152700_196609e1_mri.mnc                    100%   13MB 960.6KB/s   00:13    
jne_cihr_rodentad_r120_t1_20171128_085629_196609e1_mri.mnc                    100%   12MB 948.0KB/s   00:13    
jne_cfo_cihr_r41_t1_20170925_132808_196609e1_mri.mnc                          100%   12MB 991.5KB/s   00:12    
jne_cihr_rodentad_r43_t1_20170925_154412_196609e1_mri.mnc                     100%   13MB 919.1KB/s   00:14    
jne_cihr_rodentad_r35_t1_20170926_131446_196609e1_mri.mnc                     100%   13MB 956.1KB/s   00:13    
jne_cihr_rodentad_r123_t1_20171127_084142_196609e1_mri.mnc                    100%   13MB 946.0KB/s   00:13    
jne_cihr_rodntad_r134_t1_20170926_163940_196609e1_mri.mnc                     100%   13MB   1.1MB/s   00:11    
jne_cihr_rodentad_r44_t1_20170921_142519_262145e1_mri.mnc                     100%   13MB 952.2KB/s   00:13    
jne_cihr_rodentad_r119_t1_20171128_084924_196609e1_mri.mnc                    100%   12MB 981.6KB/s   00:12    
jne_cihr_rodentad_r135_t1_20171127_142136_196609e1_mri.mnc                    100%   13MB 943.7KB/s   00:13    
jne_cihr_rodentad_r38_t1_20170922_130238_196609e1_mri.mnc                     100%   12MB   1.0MB/s   00:12    
jne_cihr_rodentad_r46_20170925_170453_196609e1_mri.mnc                        100%   13MB 939.6KB/s   00:14    
jne_cihr_rodentad_r122_t1_20171128_111837_196609e1_mri.mnc                    100%   13MB 959.2KB/s   00:13    
jne_cihr_rodentad_r127_t1_20171127_121810_196609e1_mri.mnc                    100%   13MB   1.0MB/s   00:13    
jne_cfo_cihr_rat40_20170925_121136_196609e1_mri.mnc                           100%   12MB 778.7KB/s   00:16    
jne_cihr_rodentad_r32_t1_20170926_110123_196609e1_mri.mnc                     100%   13MB 956.1KB/s   00:13    
jne_cihr_rodentad_r128_t1_20171127_132137_196609e1_mri.mnc                    100%   13MB 899.9KB/s   00:14    
jne_cihr_rodentad_r43_t2_20180408_151827_196609e1_mri.mnc                     100%   13MB 928.6KB/s   00:13    
cfo_cihr_rodentad_r136_t2_20180516_162142_196609e1_mri.mnc                    100%   13MB   1.4MB/s   00:09    
jne_cihr_rodentad_r60_t2_20180403_115130_196609e1_mri.mnc                     100%   12MB   2.2MB/s   00:05    
jne_cihr_rodentad_r33_t2_20180403_153837_196609e1_mri.mnc                     100%   12MB   2.1MB/s   00:06    
jne_cihr_rodentad_r34_t2_20180403_165208_196609e1_mri.mnc                     100%   13MB   2.9MB/s   00:04    
cfo_cihr_rodentad_r127_t2_20180515_150452_196609e1_mri.mnc                    100%   13MB   1.8MB/s   00:07    
jne_cihr_rodentad_r45_t2_20180407_110554_196609e1_mri.mnc                     100%   13MB   3.6MB/s   00:03    
jne_cihr_rodentad_r42_t2_20180408_141217_196609e1_mri.mnc                     100%   13MB   2.1MB/s   00:06    
jne_cihr_rodentad_r36_t2_20180404_133119_196609e1_mri.mnc                     100%   13MB   2.5MB/s   00:05    
cfo_cihr_rodentad_r120_t2_20180514_134125_196609e1_mri.mnc                    100%   13MB   2.6MB/s   00:04    
jne_cihr_rodentad_r41_t2_20180408_130609_196609e1_mri.mnc                     100%   13MB   2.8MB/s   00:04    
cfo_cihr_rodentad_r121_t2_20180514_150136_196609e1_mri.mnc                    100%   13MB   3.4MB/s   00:03    
jne_cihr_rodentad_r38_t2_20180408_093107_196609e1_mri.mnc                     100%   12MB   3.5MB/s   00:03    
cfo_cihr_rodentad_r124_t2_20180515_114503_196609e1_mri.mnc                    100%   13MB   4.0MB/s   00:03    
cfo_cihr_rodentad_r135_t2_20180516_142748_196609e1_mri.mnc                    100%   13MB   5.3MB/s   00:02    
jne_cihr_rodentad_r35_t2_20180404_122210_196609e1_mri.mnc                     100%   13MB   5.1MB/s   00:02    
cfo_cihr_rodentad_r123_t2_20180514_181910_196609e1_mri.mnc                    100%   13MB   4.2MB/s   00:03    
jne_cihr_rodentad_r37_t2_20180408_091355_196609e1_mri.mnc                     100%   13MB   3.6MB/s   00:03    
jne_cihr_rodentad_r46_t2_20180404_110547_196609e1_mri.mnc                     100%   13MB   3.4MB/s   00:03    
cfo_cihr_rodentad_r137_t2_20180516_165919_196609e1_mri.mnc                    100%   13MB   3.9MB/s   00:03    
jne_cihr_rodentad_r44_t2_20180407_103624_196609e1_mri.mnc                     100%   13MB   2.7MB/s   00:04    
cfo_cihr_rodentad_r128_t2_20180515_170813_196609e1_mri.mnc                    100%   13MB   3.2MB/s   00:04    
jne_cihr_rodentad_r134_t2_20180403_131006_196609e1_mri.mnc                    100%   12MB   3.6MB/s   00:03    
cfo_cihr_rodentad_r126_t2_20180515_133638_196609e1_mri.mnc                    100%   13MB   2.4MB/s   00:05    
cfo_cihr_rodentad_r122_t2_20180514_171332_196609e1_mri.mnc                    100%   13MB   3.8MB/s   00:03    
cfo_cihr_rodentad_r119_t2_v2_20180514_131818_196609e1_mri.mnc                 100%   13MB   4.0MB/s   00:03    
cfo_cihr_rodentad_r125_t2_20180515_121611_196609e1_mri.mnc                    100%   13MB   4.3MB/s   00:03    
jne_cihr_rodentad_r32_t2_20180403_142352_196609e1_mri.mnc                     100%   12MB   2.8MB/s   00:04    
jne_cihr_rodentad_r39_t2_20180408_103246_196609e1_mri.mnc                     100%   13MB   3.3MB/s   00:03    
jne_cihr_rodentad_r40_t2_20180408_115459_196609e1_mri.mnc                     100%   13MB   3.7MB/s   00:03    
rat-preproc.o3192635.22                                                       100%  770KB   2.1MB/s   00:00    
rat-preproc.o3192635.28                                                       100%  729KB   2.4MB/s   00:00    
rat-preproc.o3192635.1                                                        100%  808KB   2.2MB/s   00:00    
rat-preproc.o3192635.10                                                       100%  782KB   2.2MB/s   00:00    
rat-preproc.o3192635.17                                                       100%  755KB   2.0MB/s   00:00    
rat-preproc.o3192635.6                                                        100%  771KB   1.8MB/s   00:00    
rat-preproc.o3192635.25                                                       100%  734KB   1.8MB/s   00:00    
rat-preproc.o3192635.2                                                        100%  766KB   2.1MB/s   00:00    
rat-preproc.o3192635.8                                                        100%  738KB   2.1MB/s   00:00    
rat-preproc.o3192635.21                                                       100%  740KB   2.1MB/s   00:00    
rat-preproc.o3192635.19                                                       100%  776KB   2.2MB/s   00:00    
rat-preproc.o3192635.13                                                       100%  745KB   2.0MB/s   00:00    
rat-preproc.o3192635.14                                                       100%  768KB   1.8MB/s   00:00    
rat-preproc.o3192635.26                                                       100%  725KB   2.0MB/s   00:00    
rat-preproc.o3192635.5                                                        100%  750KB   2.1MB/s   00:00    
rat-preproc.o3192635.16                                                       100%  763KB   2.0MB/s   00:00    
rat-preproc.o3192635.7                                                        100%  779KB   1.4MB/s   00:00    
rat-preproc.o3192635.24                                                       100%  733KB   2.3MB/s   00:00    
rat-preproc.o3192635.30                                                       100%  752KB   2.2MB/s   00:00    
rat-preproc.o3192635.29                                                       100%  743KB   2.2MB/s   00:00    
rat-preproc.o3192635.23                                                       100%  732KB   2.3MB/s   00:00    
rat-preproc.o3192635.11                                                       100%  768KB   1.4MB/s   00:00    
rat-preproc.o3192635.15                                                       100%  763KB   1.5MB/s   00:00    
rat-preproc.o3192635.27                                                       100%  728KB   1.7MB/s   00:00    
rat-preproc.o3192635.4                                                        100%  781KB   2.6MB/s   00:00    
rat-preproc.o3192635.9                                                        100%  787KB   2.1MB/s   00:00    
rat-preproc.o3192635.3                                                        100%  763KB   2.1MB/s   00:00    
rat-preproc.o3192635.20                                                       100%  772KB   1.6MB/s   00:00    
rat-preproc.o3192635.12                                                       100%  760KB   2.6MB/s   00:00    
rat-preproc.o3192635.18                                                       100%  768KB   2.2MB/s   00:00    
rat-preproc.array                                                             100%   10KB  38.9KB/s   00:00    
jne_cihr_rodentad_r39_t2_20180408_103246_196609e1_mri_preproc.mnc             100%   14MB   3.3MB/s   00:04    
cfo_cihr_rodentad_r122_t2_20180514_171332_196609e1_mri_preproc.mnc            100%   13MB   3.6MB/s   00:03    
jne_cihr_rodentad_r36_t2_20180404_133119_196609e1_mri_preproc.mnc             100%   14MB   3.3MB/s   00:04    
cfo_cihr_rodentad_r121_t2_20180514_150136_196609e1_mri_preproc.mnc            100%  586KB   1.8MB/s   00:00    
jne_cihr_rodentad_r35_t2_20180404_122210_196609e1_mri_preproc.mnc             100%   21MB   3.4MB/s   00:06    
cfo_cihr_rodentad_r128_t2_20180515_170813_196609e1_mri_preproc.mnc            100%   16MB   3.8MB/s   00:04    
jne_cihr_rodentad_r40_t2_20180408_115459_196609e1_mri_preproc.mnc             100%   22MB   4.0MB/s   00:05    
cfo_cihr_rodentad_r137_t2_20180516_165919_196609e1_mri_preproc.mnc            100%   14MB   4.4MB/s   00:03    
jne_cihr_rodentad_r38_t2_20180408_093107_196609e1_mri_preproc.mnc             100%   14MB   3.3MB/s   00:04    
cfo_cihr_rodentad_r120_t2_20180514_134125_196609e1_mri_preproc.mnc            100%   13MB   3.6MB/s   00:03    
jne_cihr_rodentad_r43_t2_20180408_151827_196609e1_mri_preproc.mnc             100%   22MB   3.0MB/s   00:07    
jne_cihr_rodentad_r42_t2_20180408_141217_196609e1_mri_preproc.mnc             100%   14MB   3.1MB/s   00:04    
jne_cihr_rodentad_r32_t2_20180403_142352_196609e1_mri_preproc.mnc             100%   14MB   2.5MB/s   00:05    
cfo_cihr_rodentad_r124_t2_20180515_114503_196609e1_mri_preproc.mnc            100%   21MB   3.3MB/s   00:06    
jne_cihr_rodentad_r33_t2_20180403_153837_196609e1_mri_preproc.mnc             100%   14MB   3.7MB/s   00:03    
jne_cihr_rodentad_r60_t2_20180403_115130_196609e1_mri_preproc.mnc             100%   13MB   3.7MB/s   00:03    
cfo_cihr_rodentad_r123_t2_20180514_181910_196609e1_mri_preproc.mnc            100%   20MB   4.6MB/s   00:04    
jne_cihr_rodentad_r46_t2_20180404_110547_196609e1_mri_preproc.mnc             100%   14MB   3.2MB/s   00:04    
jne_cihr_rodentad_r34_t2_20180403_165208_196609e1_mri_preproc.mnc             100%   14MB   3.2MB/s   00:04    
jne_cihr_rodentad_r41_t2_20180408_130609_196609e1_mri_preproc.mnc             100%   15MB 418.6KB/s   00:36    
cfo_cihr_rodentad_r126_t2_20180515_133638_196609e1_mri_preproc.mnc            100%   23MB 836.4KB/s   00:27    
jne_cihr_rodentad_r37_t2_20180408_091355_196609e1_mri_preproc.mnc             100%   14MB   1.4MB/s   00:09    
jne_cihr_rodentad_r44_t2_20180407_103624_196609e1_mri_preproc.mnc             100%   14MB   1.4MB/s   00:10    
cfo_cihr_rodentad_r135_t2_20180516_142748_196609e1_mri_preproc.mnc            100%   14MB   1.2MB/s   00:10    
cfo_cihr_rodentad_r125_t2_20180515_121611_196609e1_mri_preproc.mnc            100%   14MB   1.6MB/s   00:08    
jne_cihr_rodentad_r134_t2_20180403_131006_196609e1_mri_preproc.mnc            100%   21MB   3.1MB/s   00:06    
jne_cihr_rodentad_r45_t2_20180407_110554_196609e1_mri_preproc.mnc             100%   23MB   3.0MB/s   00:07    
cfo_cihr_rodentad_r127_t2_20180515_150452_196609e1_mri_preproc.mnc            100%   14MB   2.6MB/s   00:05    
cfo_cihr_rodentad_r136_t2_20180516_162142_196609e1_mri_preproc.mnc            100%   14MB   2.5MB/s   00:05    
cfo_cihr_rodentad_r119_t2_v2_20180514_131818_196609e1_mri_preproc.mnc         100%   13MB   3.3MB/s   00:03    
rat-preprocessing-v3.sh                                                       100% 4021    51.6KB/s   00:00    
cfo_cihr_rodentad_r40_t3_20180924_103629_196609e1_mri.mnc                     100%   13MB   3.3MB/s   00:03    
cfo_cihr_rodentad_r43_20180920_141149_196609e1_mri.mnc                        100%   13MB   4.0MB/s   00:03    
cfo_cihr_rodentad_r41_t3_20180924_113602_196609e1_mri.mnc                     100%   13MB   4.1MB/s   00:03    
cfo_cihr_rodentad_r35_t3_20180920_152152_196609e1_mri.mnc                     100%   13MB   3.6MB/s   00:03    
cfo_cihr_rodentad_r123_t3_20181127_092627_196609e1_mri.mnc                    100%   13MB   2.7MB/s   00:04    
cfo_cihr_rodentad_r38_t3_20180920_115253_196609e1_mri.mnc                     100%   13MB   2.8MB/s   00:04    
cfo_cihr_rodentad_r119_t3_20181123_143321_196609e1_mri.mnc                    100%   13MB   4.3MB/s   00:02    
cfo_cihr_rodentad_r33_t3_20180920_093748_196609e1_mri.mnc                     100%   13MB   3.2MB/s   00:03    
cfo_cihr_rodentad_r37_t3_20180920_104617_196609e1_mri.mnc                     100%   13MB   2.5MB/s   00:05    
cfo_cihr_rodentad_r136_t3_20181127_124257_196609e1_mri.mnc                    100%   13MB   2.9MB/s   00:04    
cfo_cihr_rodentad_r135_t3_new_20181127_120232_196609e1_mri.mnc                100%   13MB   3.6MB/s   00:03    
cfo_cihr_rodentad_r124_t3_20181127_103155_196609e1_mri.mnc                    100%   13MB   3.6MB/s   00:03    
cfo_cihr_rodentad_r120_t3_new_20181127_091039_196609e1_mri.mnc                100%   13MB   2.9MB/s   00:04    
cfo_cihr_rodentad_r36_t3_20180920_163850_196609e1_mri.mnc                     100%   13MB   3.4MB/s   00:03    
cfo_cihr_rodentad_r137_t3_20181127_135945_196609e1_mri.mnc                    100%   13MB   2.1MB/s   00:06    
cfo_cihr_rodentad_r32_t3_20180920_091609_196609e1_mri.mnc                     100%   13MB   2.6MB/s   00:04    
cfo_cihr_rodentad_r134_new_20180924_102128_196609e1_mri.mnc                   100%   13MB   2.4MB/s   00:05    
rat-preproc.o3192636.1                                                        100%  763KB   1.7MB/s   00:00    
rat-preproc.o3192636.17                                                       100%  735KB   2.1MB/s   00:00    
rat-preproc.o3192636.10                                                       100%  753KB   1.8MB/s   00:00    
rat-preproc.o3192636.6                                                        100%  796KB   2.3MB/s   00:00    
rat-preproc.o3192636.14                                                       100%  765KB   2.6MB/s   00:00    
rat-preproc.o3192636.2                                                        100%  782KB   2.5MB/s   00:00    
rat-preproc.o3192636.8                                                        100%  774KB   2.5MB/s   00:00    
rat-preproc.o3192636.5                                                        100%  758KB   2.1MB/s   00:00    
rat-preproc.o3192636.13                                                       100%  753KB   2.7MB/s   00:00    
rat-preproc.o3192636.11                                                       100%  751KB   2.5MB/s   00:00    
rat-preproc.o3192636.7                                                        100%  740KB   2.9MB/s   00:00    
rat-preproc.o3192636.16                                                       100%  749KB   3.0MB/s   00:00    
rat-preproc.o3192636.4                                                        100%  778KB   3.1MB/s   00:00    
rat-preproc.o3192636.12                                                       100%  739KB   2.9MB/s   00:00    
rat-preproc.o3192636.15                                                       100%  758KB   3.1MB/s   00:00    
rat-preproc.o3192636.9                                                        100%  768KB   2.9MB/s   00:00    
rat-preproc.o3192636.3                                                        100%  756KB   3.0MB/s   00:00    
rat-preprocessing-v3.sh                                                       100% 4021    52.4KB/s   00:00    
cfo_cihr_rodentad_r119_t3_20181123_143321_196609e1_mri_preproc.mnc            100%   13MB   5.8MB/s   00:02    
cfo_cihr_rodentad_r41_t3_20180924_113602_196609e1_mri_preproc.mnc             100%   13MB   4.0MB/s   00:03    
cfo_cihr_rodentad_r134_new_20180924_102128_196609e1_mri_preproc.mnc           100%   13MB   3.5MB/s   00:03    
cfo_cihr_rodentad_r33_t3_20180920_093748_196609e1_mri_preproc.mnc             100%   12MB   3.6MB/s   00:03    
cfo_cihr_rodentad_r120_t3_new_20181127_091039_196609e1_mri_preproc.mnc        100%  565KB   2.1MB/s   00:00    
cfo_cihr_rodentad_r137_t3_20181127_135945_196609e1_mri_preproc.mnc            100%   13MB   3.9MB/s   00:03    
cfo_cihr_rodentad_r37_t3_20180920_104617_196609e1_mri_preproc.mnc             100%   12MB   3.2MB/s   00:03    
cfo_cihr_rodentad_r35_t3_20180920_152152_196609e1_mri_preproc.mnc             100%   15MB   4.2MB/s   00:03    
cfo_cihr_rodentad_r40_t3_20180924_103629_196609e1_mri_preproc.mnc             100%   13MB   4.3MB/s   00:02    
cfo_cihr_rodentad_r135_t3_new_20181127_120232_196609e1_mri_preproc.mnc        100%   22MB   2.4MB/s   00:08    
cfo_cihr_rodentad_r43_20180920_141149_196609e1_mri_preproc.mnc                100%   13MB   3.4MB/s   00:03    
cfo_cihr_rodentad_r38_t3_20180920_115253_196609e1_mri_preproc.mnc             100%   12MB   3.6MB/s   00:03    
cfo_cihr_rodentad_r124_t3_20181127_103155_196609e1_mri_preproc.mnc            100%   13MB   3.7MB/s   00:03    
cfo_cihr_rodentad_r123_t3_20181127_092627_196609e1_mri_preproc.mnc            100%   14MB   3.3MB/s   00:04    
cfo_cihr_rodentad_r136_t3_20181127_124257_196609e1_mri_preproc.mnc            100%   22MB   2.2MB/s   00:09    
cfo_cihr_rodentad_r36_t3_20180920_163850_196609e1_mri_preproc.mnc             100%   14MB   2.7MB/s   00:05    
cfo_cihr_rodentad_r32_t3_20180920_091609_196609e1_mri_preproc.mnc             100%   13MB   3.4MB/s   00:03    
rat-preproc.array                                                             100% 8295    94.1KB/s   00:00    
rat-preproc.o3192637.7                                                        100%  774KB   2.3MB/s   00:00    
rat-preproc.o3192637.3                                                        100%  756KB   1.6MB/s   00:00    
rat-preproc.o3192637.9                                                        100%  764KB   2.4MB/s   00:00    
rat-preproc.o3192637.10                                                       100%  767KB   2.3MB/s   00:00    
rat-preproc.o3192637.4                                                        100%  764KB   2.5MB/s   00:00    
rat-preproc.o3192637.6                                                        100%  773KB   2.5MB/s   00:00    
rat-preproc.o3192637.1                                                        100%  752KB   2.6MB/s   00:00    
rat-preproc.o3192637.11                                                       100%  753KB   2.8MB/s   00:00    
rat-preproc.o3192637.5                                                        100%  777KB   2.5MB/s   00:00    
rat-preproc.o3192637.8                                                        100%  745KB   2.7MB/s   00:00    
rat-preproc.o3192637.2                                                        100%  745KB   2.2MB/s   00:00    
cfo_cihr_rodentad_r33_t4_20190129_131248_196609e1_mri_preproc.mnc             100%   13MB   3.9MB/s   00:03    
cfo_cihr_rodentad_r37_t4_20190129_162510_196609e1_mri_preproc.mnc             100%   13MB   4.1MB/s   00:03    
cfo_cihr_rodentad_r134_t4_20190130_071637_196609e1_mri_preproc.mnc            100%   13MB   4.7MB/s   00:02    
cfo_cihr_rodentad_r38_t4_20190129_164143_196609e1_mri_preproc.mnc             100%   20MB   4.2MB/s   00:04    
cfo_cihr_rodentad_r32_t4_20190129_121434_196609e1_mri_preproc.mnc             100%   13MB   3.6MB/s   00:03    
cfo_cihr_rodentad_r41_t4_20190207_150908_196609e1_mri_preproc.mnc             100%   13MB   3.4MB/s   00:03    
cfo_cihr_rodentad_r136_t4_20190313_153501_196609e1_mri_preproc.mnc            100%   14MB   2.6MB/s   00:05    
cfo_cihr_rodentad_r120_t4_20190221_081226_196609e1_mri_preproc.mnc            100%  563KB   1.3MB/s   00:00    
cfo_cihr_rodentad_r35_t4_20190129_141704_196609e1_mri_preproc.mnc             100%   13MB   1.5MB/s   00:09    
cfo_cihr_rodentad_r137_t4_20190313_172443_196609e1_mri_preproc.mnc            100%   14MB   3.7MB/s   00:03    
cfo_cihr_rodentad_r40_t4_20190207_140234_196609e1_mri_preproc.mnc             100%   14MB   3.5MB/s   00:03    
cfo_cihr_rodentad_r32_t4_20190129_121434_196609e1_mri.mnc                     100%   13MB   3.5MB/s   00:03    
cfo_cihr_rodentad_r120_t4_20190221_081226_196609e1_mri.mnc                    100%   13MB   2.3MB/s   00:05    
cfo_cihr_rodentad_r33_t4_20190129_131248_196609e1_mri.mnc                     100%   13MB   1.8MB/s   00:07    
cfo_cihr_rodentad_r41_t4_20190207_150908_196609e1_mri.mnc                     100%   13MB   3.6MB/s   00:03    
cfo_cihr_rodentad_r37_t4_20190129_162510_196609e1_mri.mnc                     100%   13MB   4.4MB/s   00:02    
cfo_cihr_rodentad_r40_t4_20190207_140234_196609e1_mri.mnc                     100%   13MB   3.4MB/s   00:03    
cfo_cihr_rodentad_r134_t4_20190130_071637_196609e1_mri.mnc                    100%   13MB   3.9MB/s   00:03    
cfo_cihr_rodentad_r136_t4_20190313_153501_196609e1_mri.mnc                    100%   13MB   4.3MB/s   00:02    
cfo_cihr_rodentad_r35_t4_20190129_141704_196609e1_mri.mnc                     100%   13MB   4.4MB/s   00:02    
cfo_cihr_rodentad_r38_t4_20190129_164143_196609e1_mri.mnc                     100%   13MB   1.7MB/s   00:07    
cfo_cihr_rodentad_r137_t4_20190313_172443_196609e1_mri.mnc                    100%   13MB   3.2MB/s   00:04    
rat-preprocessing-v3.sh                                                       100% 4021    46.4KB/s   00:00    
rat-preproc.array                                                             100% 7225    74.2KB/s   00:00    
(base) Chriss-MBP-3:~ chrisrafiaa$ cd desktop
(base) Chriss-MBP-3:desktop chrisrafiaa$ cd MINC/
(base) Chriss-MBP-3:MINC chrisrafiaa$ source /opt/minc/1.9.17/minc-toolkit-config.sh
(base) Chriss-MBP-3:MINC chrisrafiaa$ cd MINC_t1/WTxWT_t1/
(base) Chriss-MBP-3:WTxWT_t1 chrisrafiaa$ ls
logs			preprocessed_minc	rat-preprocessing-v3.sh	unprocessed_minc
(base) Chriss-MBP-3:WTxWT_t1 chrisrafiaa$ cd preprocessed_minc/
(base) Chriss-MBP-3:preprocessed_minc chrisrafiaa$ ls
jne_cfo_cihr_r41_t1_20170925_132808_196609e1_mri_preproc.mnc
jne_cfo_cihr_rat39_t1_20170925_105928_196609e1_mri_preproc.mnc
jne_cfo_cihr_rat40_20170925_121136_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r119_t1_20171128_084924_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r120_t1_20171128_085629_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r121_t1_20171128_100918_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r122_t1_20171128_111837_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r123_t1_20171127_084142_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r124_t1_20171127_085922_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r125_t1_20171127_100027_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r126_t1_20171127_110841_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r127_t1_20171127_121810_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r128_t1_20171127_132137_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r135_t1_20171127_142136_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r136_t1_20171127_152700_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r137_t1_20171127_163108_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r32_t1_20170926_110123_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r33_t1_20170926_115647_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r34_t1_20171011_114904_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r35_t1_20170926_131446_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r36_t1_20170926_141439_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r37_t1_20170922_113057_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r38_t1_20170922_130238_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r42_t1_20170925_143801_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r43_t1_20170925_154412_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r44_t1_20170921_142519_262145e1_mri_preproc.mnc
jne_cihr_rodentad_r45_t1_20170921_160435_720897e1_mri_preproc.mnc
jne_cihr_rodentad_r46_20170925_170453_196609e1_mri_preproc.mnc
jne_cihr_rodentad_r60_t1_20170926_152611_196609e1_mri_preproc.mnc
jne_cihr_rodntad_r134_t1_20170926_163940_196609e1_mri_preproc.mnc
(base) Chriss-MBP-3:preprocessed_minc chrisrafiaa$ display jne_cihr_rodntad_r134_t1_20170926_163940_196609e1_mri_preproc.mnc
Input jne_cihr_rodntad_r134_t1_20170926_163940_196609e1_mri_preproc.mnc
Objects input.
^C
(base) Chriss-MBP-3:preprocessed_minc chrisrafiaa$ ssh rafchr@ps395560.dreamhostps.com -p 8764
rafchr@ps395560.dreamhostps.com's password: 
Welcome to Ubuntu 14.04.6 LTS (GNU/Linux 4.9.165-0409165-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Sat Nov 23 23:59:56 EST 2019

  System load:  2.65             Processes:            1056
  Usage of /:   2.5% of 1.67TB   Users logged in:      0
  Memory usage: 26%              IP address for bond0: 172.16.67.230
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

1 update can be installed immediately.
0 of these updates are security updates.
To see these additional updates run: apt list --upgradable

Your Hardware Enablement Stack (HWE) is supported until April 2019.
*** System restart required ***
Last login: Sat Nov 23 23:56:43 2019 from localhost
rafchr@cicus03:~$ cd /data/near/chris
rafchr@cicus03:/data/near/chris$ cd scripts/
rafchr@cicus03:/data/near/chris/scripts$ ls
dcm2mnc.bash  exceptions.txt  pipeline.log  preprocessing.bash  rat-preproc.bash  rat-preprocessing-v3.sh
rafchr@cicus03:/data/near/chris/scripts$ vim dcm2mnc.bash 

# removing the file names that arent using the same scan number
egrep -v ${exceptions} fileNames.txt > allNames.txt

# Deleting temporary file
 rm fileNames.txt


# there will be a .txt file named exceptions.txt
# it will have the full file names for the DICOM
# exceptions (put in manually)

# appending exception file names to overall list
#cat exceptions.txt >> allNames.txt

# now, allNames.txt has all the file names we will be using

while read line; do
# reading each line and converting the files from DICOM to MINC
#echo $line
dcm2mnc -dname '' --verbose ${DICOM_directory}/${line} $MINC_directory
done < allNames.txt

rm allNames.txt
"
'''
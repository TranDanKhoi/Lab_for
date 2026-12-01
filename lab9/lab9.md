# Lab 9 Forensic

Link bài: https://github.com/vonderchild/digital-forensics-lab/tree/main/Lab%2009

### 1. Flag 1 & 3 & 5

```bash
docker history --no-trunc secrets:s3cr3ts 
IMAGE                                                                     CREATED       CREATED BY                                                                                                             SIZE      COMMENT
sha256:27b200a787553581f1a9e42556052f7e38113539224093834b7f48a03693c879   3 years ago   /bin/sh -c rm flag1.txt flag2-part1.txt flag2-part2.txt                                                                0B        
<missing>                                                                 3 years ago   /bin/sh -c #(nop) COPY file:6ef34e5380a44211b9a1336d3300c11cce3ef0732401b6fc79c75537b52dd8b4 in /var/log/secret.txt    76B       
<missing>                                                                 3 years ago   /bin/sh -c #(nop)  CMD ["sh" "-c" "echo flag{th1s_w4s_4n0th3r_34sy_0n3}"]                                              0B        
<missing>                                                                 3 years ago   /bin/sh -c #(nop)  ENV flag3=flag{3nv1r0nm3nt_v4r1abl3s_1ns1d3_c0nta1n3rs}                                             0B        
<missing>                                                                 3 years ago   /bin/sh -c #(nop) ADD file:98bab9b9ce20513b87aa5b8bd91704bbc7b456faf5802c62a22ff6eace1748c2 in flag2-part2.txt         29B       
<missing>                                                                 3 years ago   /bin/sh -c #(nop) COPY file:18bb1c378ff7a547a1e36fe433b3d7adfc2ae56fd1eb6975efd6fa5153e88d14 in flag2-part1.txt        25B       
<missing>                                                                 3 years ago   /bin/sh -c echo "flag{th1s_w4s_4n_34sy_0n3}" > flag1.txt                                                               27B       
<missing>                                                                 3 years ago   /bin/sh -c #(nop)  CMD ["/bin/sh"]                                                                                     0B        
<missing>                                                                 3 years ago   /bin/sh -c #(nop) ADD file:9a4f77dfaba7fd2aa78186e4ef0e7486ad55101cefc1fabbc1b385601bb38920 in /                       7.05MB
```

### 2. Flag 2 & secret

Em extract file `.tar` thì vô đọc thì thấy flag2 **flag{dr34d_1t_run_f0r_1t_d3st1ny_4rr1v3s_4ll_7h3_s4m3}** và secret **flag{c0ngr4ts_0n_f1nd1ng_th3_n0t_s0_w3ll_h1dd3n_s3cr3t}**



## 输入格式

```
chr1
0.55555
0.8888
chr2
0.66666
0.88888
chr3
0.999999
0.666666
```

## 输出文件格式(求每个chr的平均值)

```
chr1	0.722175
chr2	0.77777
chr3	0.8333325
```


## 代码

```
# -*- coding: utf-8 -*-
"""
Created on Thu Mar 15 19:28:57 2018

@author: l00424630
"""
import os

def splitData(data_path, outdir):
    if not os.path.exists(outdir):
        os.makedirs(outdir)
    fr = open(data_path, "r")
    prefix = "chr1"
    fw = open(prefix.strip(), "w")
    for line in fr.readlines():
        if "chr" in line:
            prefix = line
            fw.close()
            fw = open(outdir + "/" + prefix.strip(), "w")
        else:
            fw.write(line)
    fw.close()
    
def computeAvg(datadir, outfile):
    filelist = os.listdir(datadir)
    fw = open(outfile, "w")
    dataMat = []
    for filename in filelist:
        fr = open(datadir + "/" + filename, "r")
        row = []
        for line in fr.readlines():
            row.append(float(line.strip()))
            print row
        avg = sum(row)/len(row)
        tempArr = []
        tempArr.append(filename)
        tempArr.append(avg)
        dataMat.append(tempArr)
        
        outCache = filename + "\t" + str(avg) + "\n"
        fw.write(outCache)
    return dataMat
    
    
if __name__=="__main__":
    os.chdir("E:\zola") 
    data_path = r"E:\zola\data.txt"  #输入数据
    outdir = r"E:\zola\chrdata"      #输出路径，初始为空，不能有任何内容
    
    splitData(data_path, outdir)
    
    #outfile 输出文件
    outfile = r"E:\zola\out.txt"
    dataMat = computeAvg(outdir, outfile)
    
```
# **Lab1 Preview Report**

## **Topics**

1. Introduce two ways of Booting  embedded Linux for Nitrogen6X

### **Introduction**

boot loader（U-boot):boot loader是在操作系統的內核運行之前運行的一段程序，通過這段程序，我們可以初始化硬體設備，建立內存空間的映射圖，將軟硬體環境帶到一個合適的狀態，以便為最後調用操作系統內核準備好正確的環境。U-boot是boot loader的一種，它的工作模式有啟動下載模式和加載模式。
gparted:linux下的一款分區工具，可以方便創建、刪除分區，也可以調整分區的大小，移動分區的位置。
tftp:一個傳輸文件的簡單協議，基於UDP協議而實現。

### **Related parts of our lab**
實驗的目標是引導Nitrogen6X嵌入式Linux。我們將演示兩種不同的引導程式。都將首先引導到U-boot(引導)。第一種方法將從主機下載內核和記憶體虛擬碟rootfs tftp和引導到內核ramfs分區駐留在DRAM。第二種方法檢索內核從微型SD卡和開機檔案系統在微型SD(ext3分區)。

過程：
方法一：安裝和啟動米串列終端
　　    安裝/更新U-boot Nitrogen6x

方法二：用記憶體虛擬碟安裝TFTP伺服器和引導
　　    安裝內核和rootfs SD卡

### ** Questions about the topic or our lab**
這兩種booting方法有什麼差別嗎？


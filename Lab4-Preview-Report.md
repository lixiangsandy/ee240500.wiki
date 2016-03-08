# Lab 4 NFS root for embedded development
## Topics
* Network file systems (do not limited to NFS only) 

## Network file systems

 * **Introduction**

NFS 就是 Network FileSystem 的縮寫，最早之前是由 Sun 這家公司所發展出來的。它最大的功能就是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案 (share files)。所以，你也可以簡單的將他看做是一個檔案伺服器 (file server) 呢！這個 NFS 伺服器可以讓你的 PC 來將網路遠端的 NFS 伺服器分享的目錄，掛載到本地端的機器當中， 在本地端的機器看起來，那個遠端主機的目錄就好像是自己的一個磁碟分割槽一樣 (partition)！使用上面相當的便利！


GStreamer是一個pipeline-based多媒體框架寫在C程式設計語言的類型系統基於GObject。GStreamer允許程式師創建各種處理元件,包括簡單的音訊播放,音訊和視頻播放,錄音,播放和編輯。管道設計作為基礎來創建許多類型的多媒體應用,如視頻編輯,流媒體廣播和媒體播放機。它被設計工作在多種作業系統上,例如基於Linux的作業系統,bsd,OpenSolaris,Android,OS X,iOS,窗戶,OS / 400。

 * **Related parts of our lab**

在本次實驗中，我們將學習如何設置一個NFS服務器，如何掛載NFS倒出目錄，如何使用NFS目錄作為Nitrogen6X根目錄，以及最後將學習如何使用gstreamer去控制Nitrogen6X上的攝像頭。實驗將分為五個階段，首先是工作目錄的準備，接著我們將在linux上建立NFS服務并掛載NFS到linux系統上,然後將NFS目錄作為Nitrogen6X的文件存儲根目錄（此步消除出了板子存儲空間的限制），接著我們將NFS導入板子中。最後，我們用gstreamer去控制板子上的攝像頭或網絡攝像頭。

* **Questions about the topic or our lab**

使用NFS雖然可以解決存儲空間的問題，但是否安全？
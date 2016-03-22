# Title: 比賽走迷宮

## Objective：

可以使用三軸加速器來模擬走迷宮(自己一人走迷宮)。Final設計sensor並編寫程式讓車子可以自己走迷宮（使用助教提供的迷宮）。讓車子跟使用者(用三軸加速器來走迷宮)比賽看誰先走出迷宮。 

## List of software or hardware components：
 
### hardware

Boe-Bot Robot

Nitrogen6x Board

3-axis accelerometers

### software

Javasrcipt

Html

## Schematic or flow diagram of your system 

小車行走時不斷掃描周圍狀況，利用超聲波測距或紅外測距來計算小車與障礙物之距離，將距離信息通過無線通訊傳到板子上，再由板子上寫好的程式對數據進行分析并發出指令控制小車動作，使小車順利走出迷宮。
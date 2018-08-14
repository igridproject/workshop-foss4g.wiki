BigStream Workshop @foss4g wiki!

## BigStream Project
* [Project on GitHub](https://github.com/igridproject/node-bigstream)
* [Installation Guide](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide)
* [BigStream On Docker](https://github.com/igridproject/bigstream-docker)
## BigStream API Configuration
ค่า Default ในกรณีติดตั้ง BigStream ใน VM ตัวอย่าง
```
Control API :: http://192.168.56.2:19980/v1.2
Storage API :: http://192.168.56.2:19080/v1.2
```
## HTTP Push Channel
* URL Pattern :: http://192.168.56.2:19180/appKey?key1=val1&key2=val2
* Example
  * Send msg=hello,name=kamron to appKey `ex01` 
```
GET :: http://192.168.56.2:19180/ex01?msg=hello&name=kamron
```
## Workshop Tool
* BigStream Console :: [Download](http://www.igridproject.info/owncloud/index.php/s/IhFsygq1Xls7Up6)
* VirtualBox :: https://www.virtualbox.org/wiki/Downloads
* PostMan :: https://www.getpostman.com/apps
* Putty :: https://www.putty.org
## Resource URL
* Storage Documentation :: [View](https://docs.google.com/document/d/1yMsHnJAIxFWTyjCRJtWfJtHs-blxiNF6nvCUEKU4mJ8/edit?usp=sharing)
* Controller API Documentation :: [View](https://docs.google.com/document/d/1q4bEDyeXzdsUE3QI1OHuN4YLaKfIaKhQu-A5Q65I_q8/edit?usp=sharing)
* Presentation :: [Slide](https://drive.google.com/file/d/1Oni4Lt06G9vraN99uwnW1FysqAE7tlw5/view?usp=sharing)
* DashBoard :: http://freeboard.igridproject.info
* Line Notify :: https://notify-bot.line.me/th/
* Open Weather API :: https://openweathermap.org
* TMD Radar :: http://weather.tmd.go.th
* TMD API :: http://data.tmd.go.th/api/index1.php
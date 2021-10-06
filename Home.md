# **Technical Design Document**

![](RackMultipart20211006-4-q7eh20_html_16f89748a8082b37.png)

# **[INCREMENTAL GAME]**

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **11/09/2021** | V1.0 | Azki | Initial Document |
| **03/10/2021** | V1.1 | Azki | Penambahan fitur Load/Save |

**Table of Content**

[Template Version history](about:blank)[1](about:blank)

[Content version history](about:blank)[2](about:blank)

[Table of Content](about:blank)[3](about:blank)

[1Introduction](about:blank)[4](about:blank)

[2Technical Overview](about:blank)[4](about:blank)

[2.1Target System Requirements](about:blank)[4](about:blank)

[2.2Tools Used](about:blank)[4](about:blank)

[2.3Engines &amp; Middleware](about:blank)[5](about:blank)

[2.4File Format](about:blank)[5](about:blank)

[2.5Technical Code](about:blank)[5](about:blank)

[3Technical Feature](about:blank)[5](about:blank)

[3.1Feature A](about:blank)[5](about:blank)

[3.2Feature B](about:blank)[6](about:blank)

[4Technical Design](about:blank)[6](about:blank)

[4.1System Architecture](about:blank)[6](about:blank)

[4.2Class Diagram](about:blank)[7](about:blank)

[4.3Database Diagram](about:blank)[8](about:blank)

[5Administrative Data](about:blank)[8](about:blank)

[5.1Server](about:blank)[8](about:blank)

[5.2Database](about:blank)[8](about:blank)

[5.3Other](about:blank)[8](about:blank)

[6Reusable Codes](about:blank)[8](about:blank)

[6.1FB Module](about:blank)[8](about:blank)

[6.2Blablabla Module](about:blank)[9](about:blank)

[7Other Notes](about:blank)[9](about:blank)

￼

1. **Introduction**

Game incremental, juga dikenal sebagai game clicker, game mengklik, atau game ketuk, adalah video game yang gameplaynya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali.

  1. _ **Purpose &amp; Objective** _

Incremental game bertujuan untuk memudahkan player dalam bermain game, hanya perlu mengklik layar maka player sudah mendapatkan poin.

  1. _ **Project Scope** _

Pada game ini akan diimplementasikan fitur-fitur berikut:

- Unlock dan upgrade item
- Tap layar untuk mendapatkan poin
- Achievement
- Save/Load game

1. **Technical Overview**
  1. _ **Target System Requirements** _

**Platform/OS** : Windows XP/7/8/10, Android 4.1 API level 16.

**RAM** : Windows 1GB, Android 512MB.

  1. _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Programming** | Unity | **Unity 2018.3.3** |
| **Programming** | Android SDK + OpenJDK | **1.8.0\_152** |
| **Programming** | Android NDK | **Android NDK r16b** |
| **Service** | Firebase | **8.3.0** |

  2. _ **Engines &amp; Middleware** _

Game ini akan dibuat dengan menggunakan Unity2D game engine, untuk mempermudah mendevelope game

  1. _ **File Format** _

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| **Assets** | .PNG | Asset yang dipakai di dalam game |
| **Scripts** | .CS | Game Script |

  1. _ **Technical Code** _
    1. **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform** | Pc Windows, Android Mobile |
| **Programming language** | C# |

1. **Technical Feature**
  1. _ **Fitur A** _

_Penjelasan fitur dan problem yang dihadapi, dan solusinya_

    1. **Solution 1**

Game Incremental memiliki item untuk di upgrade

    1. **Solution 2**

Setiap level membutuhkan coin yang sudah ditentukan

    1. **Selected Implementation**

Upgrade item memiliki button untuk ditekan dan akan mengupgrade item

1. **Technical Design**
  1. _ **Class Diagram** _

![](https://drive.google.com/file/d/13ZilbeaXB0V07DVJGPZASneQy_EFhXKU/view?usp=sharing)

  1. _ **Activity Diagram** _

![](https://drive.google.com/file/d/13_0BMRhCkVvcgkTt5Hs2FSsqaecIPbbq/view?usp=sharing)

1. **Administrative Data**
  1. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google Firebase Account | azkifr@gmail.com | Akun gmail |
| Username | azkifr | Username firebase |
| Password | \*\*\*\*\*\*\*\* | Password firebase |

1. **Reusable Codes**

- TapText.cs : menampilkan teks ketika player meng-klik coin.
- ResourceController.cs : mengatur resource config, resource parent, resource prefab, tap text prefab, gold idon, gold info, dan auto collect info.
- AchievementController.cs : mengatur achievement, menampilkan pop up achievement, dan mengatur tipe-tipe achievement.
- GameManager.cs : Digunakan untuk mengatur resource button, image, deskripsi, upgrade cost, dan unlock cost.
- AnalysisManager.cs : Digunakan untuk menganalisis game dan para player yang sedang online.

  1. _ **Modul A** _
    1. **Description**

Modul ini digunakan untuk mengimplementasikan Technical Design Document tugas programming chapter 9 DiLo

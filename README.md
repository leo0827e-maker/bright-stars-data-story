About Me
我是高于雅，雖然我是生科系的學生，但我在天文方面上也有極大的興趣。這次人工智慧概論的期末作業讓我們利用python去做一些資料整理，想藉此整理看看，是否星星與其一些數據之間有什麼關係。

My Question
夜空中肉眼看起來最亮的星星，真的都是離地球比較近的嗎？還是因為它們本身發出的光芒特別強大，所以即使在很遠的地方也看起來很亮？

My Dataset
本專案使用的資料皆由網路上查詢，收15顆恆星的天文資料，包括每顆恆星的中英文名稱、距離地球光年數、視星等（Apparent_Magnitude）及絕對星等（Absolute_Magnitude）。其中星等數越小表示越亮，負值就是非常明亮。
https://starwalk.space/en/news/top-7-brightest-stars-in-the-sky
https://stellardiscovery.com/brightest-stars-in-the-sky/
https://en.wikipedia.org/wiki/List_of_brightest_stars
https://www.britannica.com/science/list-of-brightest-stars-2231574

Python Tools
本次分析主要使用AI輔助撰寫程式內容，並在 Google Colab 執行。讀取 CSV 資料檔，並計算平均距離、最近與最遠距離等基本統計數據。繪製散佈圖，並反轉星等座標軸（讓越亮的星星顯示在越上方），方便直覺觀察距離與亮度的關係。

Results
根據這 15 顆恆星的資料，它們距離地球的平均約為221.80 光年，最近的是南門二約 4.37 光年，最遠的是參宿七約 860.00 光年。
![Distance vs. Apparent Magnitude](images/figure1.png)

圖一（距離 vs. 視星等）：散佈圖顯示恆星距離地球的遠近與「肉眼看到的亮度（視星等）」之間沒有明顯的線性關係；有些距離很遠的星星看起來依然很亮。

![Distance vs. Absolute Magnitude](images/figure2.png)

圖二（距離 vs. 絕對星等）：改看代表真實發光能力的絕對星等後，此圖就有明顯的線性趨勢，可以看出距離較遠的亮星往往具有較低的（負值較大的）絕對星等，代表它們本身發光能力極強。


Code I Can Explain

avg_distance = df["Distance_LightYears"].mean()

closest_star = df.loc[df["Distance_LightYears"].idxmin(), "Chinese_Name"]

farthest_star = df.loc[df["Distance_LightYears"].idxmax(), "Chinese_Name"]

1.是去表格 df 抓出距離光年的資料，用 .mean() 算出平均值，存進 avg_distance。
2.先用 .idxmin() 找出距離最短的那一列編號，再用 df.loc[... , "Chinese_Name"] 抓出那顆星星的中文名稱，存進 closest_star。
3.先用 .idxmax() 找出距離最遠的那一列編號，再抓出那顆星星的中文名稱，存進 farthest_star

plt.figure(figsize=(8, 5))

plt.scatter(
    df["Distance_LightYears"],
    df["Apparent_Magnitude"],
    color="#2B6CB0",
    s=70,
    alpha=0.85,)

plt.gca().invert_yaxis()

1.開一張新的空白畫布，設定寬 8、高 5。
2.用plt.scatter（）畫散佈圖，df抓資料，X 軸放距離、Y 軸放視星等，點的顏色設為藍色（#2B6CB0），大小設 70，透明度設 0.85。
3.plt.gca()抓這張圖，.invert_yaxis()把 Y 軸上下反轉，因為星等數字越小越亮，反轉後越亮的星星會出現在越上方，比較好判讀。

How I Used GenAI
在這個專案中，我使用AI來協助我撰寫python執行程式、整理 15 顆亮星的資料欄位，並在 Google Colab 讀取檔案遇到路徑與副檔名問題時協助排錯。透過一步步與AI討論，我也學會把程式碼拆成自己看得懂的小段來解釋，並整理成最終的專案文件。

What I Learned
透過這次專案，我發現夜空中肉眼看起來很亮的星星，不一定離地球很近；許多遠方恆星之所以顯眼，是因為它們本身擁有極高的發光能力。在實作過程中，我也更認識了一些程式的基本統計操作與散佈圖繪製與座標軸設定，並學會將資料、程式碼、圖表與報告整理到 GitHub 上。

Notebook
https://colab.research.google.com/drive/1Q1nV_Wcm7WAeBf8dGD-kxUXmKhGfVRh-?usp=sharing

Project Demo Video
https://github.com/leo0827e-maker/bright-stars-data-story/blob/main/video/Video.mp4

雲端連結https://drive.google.com/file/d/17XgxfiOhM6p8yT3Xu60hPj8TL2uHiA8S/view?usp=sharing
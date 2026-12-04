怎麼問內心想要的東西是什麼
遊戲設計不應只思考「如何讓玩家玩得久」，而是該思考「這段遊玩時間到底值不值得玩家付出」。

沒有動畫的老虎機
心理學設計


**必須清楚回答「我到底為什麼要開發這款遊戲？我最想從中獲得什麼？」<br> 唯獨「開發初衷」是無法繞過的根本動力。**
5 秒驚豔（5-Second Wow）
<hr>
自己知道怎麼做讓別人體驗

TDD:教程驅動+var+func+application
机制（Mechanics，M）动态（Dynamics，D）美学（Aesthetics，A）

### 流程:認證玩法->確立美術>均衡性能+細節
需要策劃案 vs. Demo 策劃案決定上限<br><a href="https://github.com/pwhoae/Artbank/blob/main/godot/%E9%81%8A%E6%88%B2%E7%AD%96%E5%88%92.md">遊戲策划_玩法靈感</a>
<hr>

<a id="玩法"></a>
### 玩法靈感

# [不適合程式背景獨立開發者的遊戲方向]
```
ARPG（動作角色扮演遊戲）/2D 橫版過關遊戲:吃重美術/動作
MMO（大型多人線上遊戲）:高難度的技術架構+需要龐大團隊
第一人稱與第三人稱射擊遊戲:同質化
```

<a id="美術"></a>
### 美術
<h1>建議找美術包</h1>
<a href="https://github.com/pwhoae/Artbank/blob/main/godot/%E5%9C%B0%E7%BC%96%E5%8F%82%E8%80%83.md">地编参考</a>

```
洞察力+反思
性轉/擬人化

什麼是繪畫中的生命力？欣賞生命力的本質是在欣賞多樣性。世界上沒有一模一樣的物體，如果不畫出獨有的生命力，就是在忽視個性、抹殺多樣性。
觀察與抽象化動態>大型與小型上的動態強化
繪畫不是要把每一件物體都死記硬背畫一遍，而是「理解了一個東西的規律之後，可以解釋萬物」，做到舉一反三。  
人在學畫畫時往往比較放不開，而畫得好的人普遍膽子都特別大。影片歸納了畫畫膽子大的三點好處：  
敢於嘗試，打破框架:繪畫沒有絕對標準的公式，所有的技法與風格都是透過不斷嘗試摸索出來的。  
敢於修改，不留情面地推倒重來:膽子大的人面對畫錯的地方時，敢於大膽否定自己。   
敢於發問，拒絕無謂的內耗:膽子小的人往往不好意思開口求教，容易在同一個盲點上鑽牛角尖、重複犯錯。
參考 《绝区零》风格细节表现:避免平面化的造型（如平扁的武器/刀具）。必须画出块面的透视厚度与立面转折，体现强烈的体积感与空间穿插（如绳索的前后层次） 
```
<hr>

### 技巧
一、 核心理念與 Godot 基礎概念
灰盒理念（Greyboxing）：先用純色方塊代替正式美術，優先驗證「手感與玩法」是否成立（如同蓋房子先做毛坯房再裝修），避免後期修改成本過高，且能排除動畫對測試手感的干擾。
Godot 五大核心概念：
節點（Node）：最小功能單位（如樂高積木塊）。2D 座標以像素為單位（X 向右為正、Y 向下為正，因此向上跳躍速度為負值）。
場景（Scene）：多個節點組成的樹狀結構（.tscn 檔），父節點移動時子節點會跟隨；場景本身也能當作節點嵌入其他場景。
腳本（Script）：掛載在節點上的程式碼（.gd 檔），控制節點行為。
信號（Signal）：節點發生特定事件時發出的通知（如 jump 信號），供其他節點訂閱並做出反應（如後續播放音效）。
檢查器（Inspector）：右側面板，用來檢視及即時調整節點屬性，腳本中以 @export 宣告的參數也會顯示於此。

<a href="https://github.com/pwhoae/Artbank/blob/main/godot/Godot_coding.md">Godot coding</a>
1. 不要重复造轮子>Assets
2. [視差省MB+Low poly(Quaternius)+與低解析度貼圖]
3. tscn | gdscript **GD 名Tscn+number+_nodename** | assets (audio,png,glb,)
4. 收藏 property (position,rotation,scale,shape) Collision3D常用>Margin以防止穿墙。
5. 用ai寫Tween/Shader
6. tripoAI+地編
```
把圖中的結構部件按照3D資產圖一次擺放，所有結構部件不能重複，按照大中小依次排放，8k解析度，頂級攝影照片。電影級布，泛光，風格化PBR，半寫實材質搭配法線貼圖效果為主，輔以手繪質感的磨損細節，絕區零遊戲風格
```
第一步：核心構想（The Idea）概念完全由開發者自己發想，並與 Claude 進行討論與細化（例如：「這類遊戲通常有哪些機制？是否合適？」），而非盲目交由 AI 決定。  
第二步：原型製作（The Prototype）花費約 1 個半月時間，完全不碰視覺美術，僅用 Unity 中的方塊與膠囊人進行灰模（Greybox）測試。  大多數時間都花在遊玩、反覆調整速度、移動、遊戲設計、NPC 與玩家行為邏輯上。  
第三步：尋找視覺風格（The Visual Style）將原型截圖上傳給 Claude，請其針對不同風格（如微縮模型 diorama、霓虹車輛等）為 AI 繪圖工具（Nana Banana）編寫提示詞（Prompts）來尋找參考。  結合購買的現成資產、自己在 3ds Max 中製作的模型，以及混搭寫實與卡通化的獨特美學。  
第四步：資產與道具（The Assets）選定風格參考後，利用特定關鍵圖像確保所有道具風格保持一致，並由開發者親自動手修改與新增。  
第五步：環境與天氣（Environments and Weather）為了避免單一場景過於單調，開發者自行構思了各種天氣與環境主題（如雪景），並透過 Claude 協助編寫環境切換管理器（Switcher）以及雪景 Shader 等程式碼。  地形由手動雕刻，所有道具、燈光與材質皆為手動擺放與調整。  
第六步：關卡與除錯（The Level & Coding）程式碼編寫與優化、NPC 行為樹（Behavior Trees）的設計、以及錯誤除錯（Debugging），Claude 提供了大量建議，但最終採用與否、如何修改與整合均由開發者親自把關。  

### Juicy 方法
1. wennie:會讓人不知不覺地被吸引到某個地方
2. 加打擊感:只要互動就加音效|推拉摇移
3. 分段坠落血条/滴體/分段/緩沖血量
4. UI 与 3D 元素的结合:Ipad/iphone show setting/音效/粒子/字體|偽3d效果>2.5D|3d插畫
5. 建造類遊戲|派對屬性
6. In加速：先慢后快，拉满期待感。 Out减速：先快后慢，营造爆发式出场的冲击感。
7. 機制:宝箱|门|NPC|子弹|抓钩勾索,傳送門槍,coin〉升級,爬墻,動作設計：技能普攻/強化/大招,無縫第三人稱視角傳送門+robot核心就是key
8. 信息量=完成度|中間插入漫畫演出|武器立繪要立體|連段+斬殺boss 擊破 動畫+處決動畫 攻击音+受击音+攻击vector+粒子特效+相机震动|BoneAttachment3D 节点 绑定到角色的右手骨骼（Right Hand）上，使武器能随角色动作自然移动。弹反和拼刀 (signal)|skilltree+連線 5. 6. 粒子特效|camera delay|遊戲運鏡<br>
<img src="https://github.com/pwhoae/Artbank/blob/main/GPT%E7%94%9F%E6%88%90/%E6%BC%AB%E7%95%AB%E6%BC%94%E5%87%BA.jpeg" width="300" height="300"></img>
<hr>

### 遊戲參考
[過3關下棋/砍擊抖動閃光/格子黃綠/戰鬥/技能：33-》44/先手+2步/分身召喚物]
喵斯/phigro/絕區零/街霸6/小醜牌
1. 《A Short Hike》（極佳的舒適遊戲代表）
2. 3. 《Untitled Goose Game》（當個淘氣的惡霸也能很舒適）

挑战把粉丝做成游戏关卡 only up
萌萌夾擊
21點+拼點攻擊
卡反絕區零火鍋,3D 掃雷, 瘋狂鴿子3d /滾動的天空/ 號角保齡球/ 閃避球/ 滑雪/ 美夢zzz/ TNT弹道轨迹
Galumb:彈床/滾木/棍/拳頭/激光
大希王模拟器 https://game.hiro.idealland.info/
<a href="https://www.bilibili.com/video/BV1PDez63E9F/?share_source=copy_web&vd_source=d7f849d08eeb1405afe10c2ea0062d8e">【涩之炼金术～エロ文本写作指南】 </a>
<a href="https://github.com/pwhoae/Artbank/blob/main/html/Godot_html/juicy%20Idea/Godot%203D%20%E5%B0%84%E5%87%BB%E6%B8%B8%E6%88%8F%E5%85%A8%E5%A5%97%E7%89%B9%E6%95%88%203D%20%E4%BA%A4%E4%BA%92%E6%BC%94%E7%A4%BA.html">射擊遊戲   </a>
<hr>

### 運營
数据与大盘分析：Data.ai、AppAnnie、七麦数据（Qimai）。 
买量与广告出海监测：SocialPeta（广固）、Sensor Tower 


https://github.com/pwhoae/Artbank/blob/main/godot/Extra%20Game%20Prompt.md
<a href="https://github.com/pwhoae/Artbank/blob/main/godot/%E7%8E%A9%E6%B3%95%E9%9D%88%E6%84%9F.md">玩法靈感</a>

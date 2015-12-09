平台 | Android / Cocos2d-x
--------|---
問題     | <span style="color:blue;">_在android機器上，最小化程式後，或是執行其他App或系統功能後，遊戲的材質貼圖會變成黑色的<cocos2d-x>_</span>
解法     | `在 CCPlatformMacros.h，有個參數CC_ENABLE_CACHE_TEXTURE_DATA。預設 Android下為1，修改即可`
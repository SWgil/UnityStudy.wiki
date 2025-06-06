### Asset을 받아왔을 때 material들이 분홍색으로 보이는 경우
1. Window -> Rendering -> Render Pipeline Converter 클릭
2. Render Settings, Material Upgrade 체크
3. Init Converter 클릭
4. Initialize And Convert 클릭
<img src="https://github.com/user-attachments/assets/fed46276-f593-4881-8ea3-ab65cf4ad764" width="500">    

5. 변환 안되는 경우 Shader를 standard로 변경해주고 다시 시도하면 변환이 됨. (단 이런 경우 Custom shader의 기능이 소실될 수 있음)

이 문제가 발생하는 이유 및 해결법을 아주 잘 설명하는 영상 
https://www.youtube.com/watch?v=nB0r0c-SIVg
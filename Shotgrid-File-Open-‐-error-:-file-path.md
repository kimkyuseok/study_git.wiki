보통 안된다고 이렇게 캡쳐 하나 보내준다.

![image](https://github.com/kimkyuseok/study_git/assets/92570844/1ae67f60-d702-4683-9114-d82cff9f62e4)

자세히 보면 파일경로가 연결이 다른데 되었다니 하는데 

해결방법

<img width="430" alt="image" src="https://github.com/kimkyuseok/study_git/assets/92570844/c1510504-b1c2-4188-bc06-b517d23c7a91">

샷그리드 옆에 프로젝트 옆에  아래 화살표 하나 있다.   

여기서  ShotGrid Python Console... 선택

<img width="595" alt="image" src="https://github.com/kimkyuseok/study_git/assets/92570844/02622a2c-2035-4ef9-8538-d0eacc56de6e">

그럼 윈도우 하나가 생성이  되는데

```python 
import sgtk
unreg_cmd = sgtk.get_command('unregister_folders', tk)
params = {"path": "X:\VFX\moe\shot\e101\e101_s016_0010"}   ## 언레지스트 할 대상 경로
print( unreg_cmd.execute(params) )
```
오류나는 file path 적고  오른쪽 화살표 눌러주면  스크립트 실행됨

다시 프로젝트 열어서 작업하면 됨 

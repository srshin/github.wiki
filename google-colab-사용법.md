### colab에서 google driver 사용법
* 아래 커맨드를 치면 링크가 나온다. 링크를 클릭하면 auth key를 copy하여 붙여넣으면 된다. 
```
from google.colab import drive
drive.mount('/content/gdrive')
```
* gdrive가 mount되었는 지 확인 
```
!ls
gdrive	sample_data
```

### 한글 사용법
```
!apt-get update -qq
!apt-get install fonts-nanum* -qq

# 그래프를 노트북 안에 그리기 위해 설정
%matplotlib inline

# 필요한 패키지와 라이브러리를 가져옴
import matplotlib as mpl
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm

fm._rebuild()
# 그래프에서 마이너스 폰트 깨지는 문제 처리 
mpl.rcParams['axes.unicode_minus'] = False
plt.rc('font', family='NanumGothic Eco')
```
### jupyter notebook을 markdown으로 변환
`!jupyter nbconvert --to markdown 'gdrive/My Drive/Colab Notebooks/crawling_ex_gas_station.ipynb'`

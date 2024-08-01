# layout shift란?
- 말 그대로 layout이 이동하는 현상이다.
- 만약 많이 사용하는 애플리케이션 같은 경우 행동패턴이 어느정도 정해져있어 사용자가 진입하자마자 해당 버튼을 누르려고 하는데 갑자기 다른 Text 또는 Img 등 같은 요소들이 끼어들어오면서 버튼이 아래로 내려가진다. 
- 위에 문제처럼 된다면 사용자는 버튼이 아니라 엉뚱한 요소를 눌러서 의도하지 않은 액션을 하게 되는 불편을 겪게 됨.

## layout shift 검사하는 법
- lighthouse는 CLS 점수가 있는데 이것이 바로 layout shift의 점수이다. (Cumulative Layout Shift)
- devtools의 성능 탭에서 layout변경 부분

## layout shift 해결 방법
- 그렇다면 이 문제를 해결하려면 어떻게 해야하는가?
- skeleton ui를 사용해 미리 요소들의 높이 값과 넓이 값을 미리 잡아 해결

## 문제 발생
- card list에 버튼을 여러개 추가하게 되면 아래의 동영상처럼 layout shift가 발생
![image](https://github.com/user-attachments/assets/06951998-6e7e-45de-9577-e0b740d773e6)
![React-App-Chrome-2024-08-01-17-33-25](https://github.com/user-attachments/assets/c9ef2486-9091-4a35-9e41-40723d52cee2)

## 문제 해결
- react query의 isLoading을 이용해 요소의 크기를 잡아놓은 skeleton ui를 적용해서 해결<br/>
![image](https://github.com/user-attachments/assets/af66b824-d2c5-40b4-a5e1-a0845b2a03df)
- 적용 후에는 layout이 사라짐 <br/>
![image](https://github.com/user-attachments/assets/c46192fa-2809-4d39-9557-5dea932d7767)





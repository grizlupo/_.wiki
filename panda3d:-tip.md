### 좌표공간 바꾸기
주어진 좌표를 다른 좌표공간의 좌표로 바꾸려면?

현 좌표공간을 목표 좌표공간으로의 변환을 만든다.
```
  transform = src_space.get_transform(dst_space)
```
바꿀 좌표에 변환을 적용한다.
```
  point * transform->get_mat()
```
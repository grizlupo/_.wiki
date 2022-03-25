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

### CollisionHandlerEvent 패턴
CollisionHandlerEvent은 두 물체가 처음으로 충돌할 때, 충돌이 계속 이어질 때, 충돌을 벗어날 때 이벤트를 발생시킨다.

충돌 이벤트는 키보드나 마우스 이벤트와 달리 미리 정해진 이름이 있는 게 아니라 addInPattern, addAgainPattern, addOutPattern으로 이름의 모양새를 등록하게 되어 있다.

예를 들어 `handler.addInPattern("%fn-into-%in")` 이라고 했고, 두 물체의 이름이 `comet`과 `earth`라면 `comet-into-earth`라는 이름의 이벤트를 사용할 수 있다. 즉, `base.accept("comet-into-earth", self.apocalypse)`라고 하면 혜성과 지구의 충돌이 감지될 때 종말 메소드가 호출되게 된다.

패턴에 사용된 %fn과 %in이 각각 From 물체의 이름과 Into 물체의 이름으로 대체되어 실제 이벤트 이름이 된다. 따라서 그 밖에 `sun`이나 `moon` 같은 물체가 더 있다면 `moon-into-earth`라거나 `earth-into-sun` 같은 이벤트도 가능하다.

물체의 이름뿐 아니라 물체의 태그도 사용할 수 있다. 태그는 `getNetTag`로 검토되기 때문에 해당 물체에 직접 등록된 것이 아니더라도 계층 구조 내에서 찾아지기만 하면 된다.

%(tag)ft, %(tag)it가 각각 태그의 값으로 대체된다.

예를 들어 물체에 `ObjectKind`라는 태그가 있고, `star`, `planet`, `satellite` 등의 값이 가능하다면, `%(ObjectKind)ft-into-%(ObjectKind)it`라는 패턴은 `planet-into-star`나 `satellite-into-planet`같은 이벤트 이름이 가능하다. 혹은 이름과 태그를 섞어서 `%(ObjectKind)ft-into-%in` 패턴에서는 `planet-into-sun` 같은 이벤트 이름도 가능하다.

%(tag)fh, %(tag)fx, %(tag)ih, %(tag)ix는 각각 태그가 있는지 없는지를 판단한다. `대체`가 아니라 `판단`만 한다. 따라서 실제 이벤트 이름에서 이 부분에는 아무것도 없다.

예를 들어 `starship`이라는 물체가 있다면, `%fn-into-all%(ObjectKind)ih` 패턴에 대해 `starship-into-all`이라는 이벤트 이름이 가능한데, 이는 Into 물체가 ObjectKind라는 태그를 가지고 있을 때만 가능하다. 태그의 값은 상관없다. `star`여도 `planet`여도 상관없다. 태그가 있기만 하면 된다.

%fs와 %is는 `CollisionSolid`의 `tangible` 값으로 대체된다. tangible이면 't' intangible이면 'i'로 대체된다. 설명서에 tangible은 `CollisionHandlerPusher`가 물체를 다루는 방법에 대한 설정인 것으로 되어 있다. tangible이면 다른 물체가 이를 가로지를(intersect) 수 없고, intangible이면 무시해 버리므로 이벤트가 발생하지 않는다고 설명하고 있다. 따라서 %fs와 %is는 `CollisionHandlerPusher`가 아닌 핸들러에서 이 값을 활용하기 위한 용도로 파악된다.

마지막으로 %ig는 Into 물체가 `CollisionNode`인지 `GeomNode`인지에 따라 각각 'c'와 'g'로 대체된다. 뭔지 감은 오는데 딱히 어디에 쓰면 좋겠다 싶은 생각은 없다.
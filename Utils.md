# Utils
Utils 앱은 Safe Eye 프로젝트에서 공통적으로 사용되는 기능들을 제공하는 앱입니다.<br>
이 앱은 다른 앱에서 사용할 수 있는 태그(Tag)와 상태(Status) 기능을 제공하며, 이를 통해 데이터를 분류하고 관리할 수 있습니다. 그리고 404 에러 처리를 커스터마이징할 수 있는 기능도 제공합니다.

## Models
- Tag 모델과 Status 모델<br>
  Tag 모델과 Status 모델은 Generic Foreign Key를 사용하여 다른 모델과 연결될 수 있습니다.

- 예시 코드
```python
# alarm/models.py
from utils.models import TagMixin, StatusMixin

class Alarm(TagMixin, StatusMixin, models.Model):
    # Alarm 모델 필드 정의
    # ...
```
- 코드 설명<br>
위의 코드처럼 모델에서 TagMixin과 StatusMixin을 상속받아 사용하면, Alarm 모델에 태그와 상태 기능을 쉽게 추가할 수 있습니다.<br> 
이를 통해 알람 데이터에 태그와 상태를 분류하고 관리할 수 있습니다.

## Views
- TagViewSet과 StatusViewSet<br>
  TagViewSet과 StatusViewSet은 각각 Tag 모델과 Status 모델에 대한 CRUD 작업을 수행합니다.

- 예시 코드
```python
# alarm/views.py
from utils.mixins import Custom404Mixin, IsAuthorOrReadOnly
from utils.views import CustomPageNumberPagination

class AlarmViewSet(Custom404Mixin, viewsets.ModelViewSet):
    queryset = Alarm.objects.order_by("-created_at")
    serializer_class = AlarmSerializer
    permission_classes = [IsAuthorOrReadOnly]
    pagination_class = CustomPageNumberPagination
    filter_fields = ["id", "alarm_type", "user"]
    custom_404_message = "해당 알람을 찾을 수 없습니다."
```
- 코드 설명<br>
위의 코드는 AlarmViewSet에서 Custom404Mixin과 IsAuthorOrReadOnly 권한 클래스를 사용합니다. 
IsAuthorOrReadOnly는 Django REST Framework에서 제공하는 사용자 정의 권한 클래스입니다. 이 권한 클래스는 객체에 대한 읽기 권한은 모든 사용자에게 허용하지만, 쓰기 권한은 객체의 소유자(작성자)이거나 수퍼유저인 경우에만 허용합니다. IsAuthorOrReadOnly 권한 클래스를 사용하려면 뷰 클래스의 permission_classes 속성에 해당 클래스를 추가해야 합니다. `permission_classes = [IsAuthorOrReadOnly]` 이렇게 하면 해당 뷰에 대한 권한 체크가 IsAuthorOrReadOnly 클래스에 의해 수행됩니다. 

예를 들어
1. 블로그 게시물, 댓글 등 사용자가 작성한 콘텐츠를 다루는 경우
모든 사용자가 게시물이나 댓글을 조회할 수 있지만, 작성자나 수퍼유저만 수정하거나 삭제할 수 있습니다.
2. 사용자별로 프로필, 설정 등을 관리하는 경우
모든 사용자가 다른 사용자의 프로필을 조회할 수 있지만, 자신의 프로필만 수정할 수 있습니다.
3. 특정 리소스에 대한 접근을 제어하는 경우
읽기 권한은 모두에게 허용하지만, 쓰기 권한은 해당 리소스의 소유자나 관리자에게만 부여할 수 있습니다.

## API
- /tags/와 /status/ 엔드포인트<br>
  /tags/ 엔드포인트를 통해 태그 목록을 조회하거나 새로운 태그를 생성할 수 있습니다.<br>
  /status/ 엔드포인트를 통해 상태 목록을 조회하거나 새로운 상태를 생성할 수 있습니다.<br>

- 예시 코드
```python

# alarm/serializers.py
from utils.serializers import TagSerializer, StatusSerializer

class AlarmSerializer(serializers.ModelSerializer):
    tags = TagSerializer(many=True, required=False)
    status = StatusSerializer(many=True, required=False)

    class Meta:
        model = Alarm
        fields = ["id", "user", "alarm_type", "alarm_content", "created_at", "updated_at", "tags", "status"]
```

- 코드 설명<br>
AlarmSerializer에서 TagSerializer와 StatusSerializer를 사용하여 태그와 상태 정보를 직렬화할 수 있습니다.<br>
이를 통해 알람 데이터와 함께 관련된 태그와 상태 정보를 API 응답에 포함시킬 수 있습니다.

## Uses
1. TagMixin과 StatusMixin을 사용하여 다른 모델에 태그와 상태 기능을 추가할 수 있습니다.

- 예시 코드
```python

# account/models.py
from utils.models import TagMixin, StatusMixin

class CustomUser(AbstractBaseUser, TagMixin, StatusMixin):
    # CustomUser 모델 필드 정의
    # ...
```

- 코드 설명<br>
CustomUser 모델에서 TagMixin과 StatusMixin을 상속받아 사용하면, 사용자 계정에 태그와 상태 기능을 추가할 수 있습니다. 이를 통해 사용자 계정을 분류하고 관리할 수 있습니다.<br>

2. Custom404Mixin을 사용하여 404 에러 처리를 커스터마이징할 수 있습니다.
- 예시 코드
```python

# notice/views.py
from utils.mixins import Custom404Mixin

class NoticeViewSet(Custom404Mixin, viewsets.ModelViewSet):
    queryset = Notice.objects.order_by("-created_at")
    serializer_class = NoticeSerializer
    pagination_class = CustomPageNumberPagination
    filter_fields = ["id", "title"]
    custom_404_message = "해당 공지사항을 찾을 수 없습니다."
```

- 코드 설명<br>
NoticeViewSet에서 Custom404Mixin을 사용하여 404 에러 처리를 커스터마이징할 수 있습니다.<br> 
custom_404_message 속성을 통해 사용자 정의 에러 메시지를 설정할 수 있습니다.
# Alarm
Alarm 앱은 Safe Eye 프로젝트에서 알람 기능을 제공하는 앱입니다. 이 앱은 CCTV 영상 분석 결과에 따라 알람을 생성하고 관리할 수 있는 기능을 제공합니다. 알람에는 태그와 상태를 추가하여 분류하고 관리할 수 있습니다.

## Models
- Alarm 모델<br>
  Alarm 모델은 알람 정보를 저장하는 모델입니다.

- 예시 코드
```python

# alarm/models.py
from utils.models import TagMixin, StatusMixin

class Alarm(TagMixin, StatusMixin, models.Model):
    ALARM_TYPES = (
        ("FD", "전도"),
        ("BR", "파손"),
        ("AR", "방화"),
        ("SM", "흡연"),
        ("AB", "유기"),
        ("TH", "절도"),
        ("AS", "폭행"),
        ("TV", "교통약자"),
    )

    id = models.AutoField(primary_key=True)
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.SET_NULL, null=True, blank=True)
    alarm_type = models.CharField(max_length=2, choices=ALARM_TYPES)
    alarm_content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```
- 코드 설명<br> 
Alarm 모델은 알람 유형(alarm_type), 알람 내용(alarm_content), 생성 시간(created_at), 수정 시간(updated_at) 등의 필드를 가지고 있습니다. 그리고, TagMixin과 StatusMixin을 상속받아 태그와 상태 기능을 추가하였습니다.

## Views
- AlarmViewSet<br>
  AlarmViewSet은 Alarm 모델에 대한 CRUD 작업을 수행합니다.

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

    def perform_create(self, serializer):
        if self.request.user.is_superuser:
            serializer.save(user=self.request.user)
        else:
            serializer.save()
```
- 코드 설명<br>
AlarmViewSet에서 Custom404Mixin과 IsAuthorOrReadOnly 권한 클래스를 사용하여 404 에러 처리와 권한 관리를 커스터마이징하였습니다. 그리고 perform_create 메서드를 오버라이드하여 슈퍼유저인 경우에만 알람 작성자를 설정할 수 있도록 하였습니다.

## API
- /alarms/ 엔드포인트<br>
  /alarms/ 엔드포인트를 통해 알람 목록을 조회하거나 새로운 알람을 생성할 수 있습니다.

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
AlarmSerializer에서 TagSerializer와 StatusSerializer를 사용하여 알람 데이터와 함께 관련된 태그와 상태 정보를 직렬화할 수 있습니다. 이를 통해 API 응답에 알람 데이터와 태그, 상태 정보를 포함시킬 수 있습니다.

## Uses
1. 알람 생성 및 관리<br>
CCTV 영상 분석 결과에 따라 알람을 생성하고 관리할 수 있습니다.

- 추천 예시 코드
```python

# media/views.py
from alarm.models import Alarm
from alarm.serializers import AlarmSerializer

class MediaFileViewSet(viewsets.ModelViewSet):
    # ...

    @action(detail=True, methods=["post"])
    def detect_objects(self, request, pk=None):
        media_file = self.get_object()
        # 객체 탐지 로직 수행
        # ...

        # 탐지된 객체에 따라 알람 생성
        if detected_objects:
            for obj in detected_objects:
                alarm_type = self.get_alarm_type(obj)
                alarm_content = f"{obj} 객체가 탐지되었습니다."
                alarm = Alarm.objects.create(alarm_type=alarm_type, alarm_content=alarm_content)
                alarm.tags.create(tag_type="media", tag_content=str(media_file.id))

        return Response({"message": "객체 탐지 완료"})

    def get_alarm_type(self, obj):
        # 탐지된 객체에 따라 알람 유형 결정
        if obj == "person":
            return "FD"  # 전도
        elif obj == "fire":
            return "AR"  # 방화
        elif obj == "smoke":
            return "SM"  # 흡연
        # 추가적인 알람 유형 판단 로직
        # ...
        else:
            return "OT"  # 기타
```
- 코드 설명<br> 
MediaFileViewSet에 detect_objects 액션을 추가하여 미디어 파일에 대한 객체 탐지를 수행합니다. 탐지된 객체에 따라 알람을 생성하고, 해당 알람에 미디어 파일의 ID를 태그로 추가합니다. get_alarm_type 메서드를 통해 탐지된 객체에 따라 적절한 알람 유형을 결정합니다.

2. 알람 필터링 및 검색<br>
알람을 유형, 사용자 등으로 필터링하여 조회할 수 있습니다.

- 추천 예시 코드
```python

# alarm/views.py
from django_filters import rest_framework as filters

class AlarmFilter(filters.FilterSet):
    alarm_type = filters.CharFilter(lookup_expr="exact")
    user = filters.NumberFilter(lookup_expr="exact")
    created_at_min = filters.DateTimeFilter(field_name="created_at", lookup_expr="gte")
    created_at_max = filters.DateTimeFilter(field_name="created_at", lookup_expr="lte")

    class Meta:
        model = Alarm
        fields = ["alarm_type", "user", "created_at_min", "created_at_max"]

class AlarmViewSet(Custom404Mixin, viewsets.ModelViewSet):
    queryset = Alarm.objects.order_by("-created_at")
    serializer_class = AlarmSerializer
    permission_classes = [IsAuthorOrReadOnly]
    pagination_class = CustomPageNumberPagination
    filter_backends = [DjangoFilterBackend]
    filter_class = AlarmFilter
    custom_404_message = "해당 알람을 찾을 수 없습니다."
```
- 코드 설명<br>
AlarmFilter 클래스를 정의하여 알람을 필터링할 수 있는 필드를 지정합니다. alarm_type과 user 필드를 사용하여 알람 유형과 사용자로 필터링할 수 있으며, created_at_min과 created_at_max 필드를 사용하여 생성 날짜 범위로 필터링할 수 있습니다. AlarmViewSet에서 filter_class 속성에 AlarmFilter를 지정하여 필터링 기능을 활성화합니다.

3. 알람 통계 및 대시보드<br>
알람 데이터를 기반으로 통계 정보를 생성하고 대시보드에 표시할 수 있습니다.

- 추천 예시 코드
```python

# alarm/views.py
from django.db.models import Count
from rest_framework.decorators import action
from rest_framework.response import Response

class AlarmViewSet(Custom404Mixin, viewsets.ModelViewSet):
    # ...

    @action(detail=False, methods=["get"])
    def stats(self, request):
        alarm_stats = Alarm.objects.values("alarm_type").annotate(count=Count("id"))
        return Response(alarm_stats)

# dashboard/views.py
from alarm.models import Alarm
from django.db.models import Count
from rest_framework.views import APIView
from rest_framework.response import Response

class DashboardView(APIView):
    def get(self, request):
        total_alarms = Alarm.objects.count()
        alarm_stats = Alarm.objects.values("alarm_type").annotate(count=Count("id"))
        latest_alarms = Alarm.objects.order_by("-created_at")[:5]

        data = {
            "total_alarms": total_alarms,
            "alarm_stats": alarm_stats,
            "latest_alarms": AlarmSerializer(latest_alarms, many=True).data,
        }
        return Response(data)
```
- 코드 설명<br>
AlarmViewSet에 stats 액션을 추가하여 알람 유형별 개수를 반환하는 API를 제공합니다. DashboardView에서는 전체 알람 개수, 알람 유형별 통계, 최신 알람 목록 등의 정보를 조합하여 대시보드에 필요한 데이터를 반환합니다.
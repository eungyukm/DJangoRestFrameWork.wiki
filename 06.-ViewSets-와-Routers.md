ViewSets & Routers
=======================       
01. ViewSets      
 - ViewSets는 View를 제공하지 않는다는 점을 제외하면 클래스와 거의 동일합니다.    

02. views.py를 아래와 같이 작성합니다.    
```
from django.shortcuts import get_object_or_404, render
from rest_framework import viewsets, status
from rest_framework.request import Request
from posts.models import Post
from posts.serializers import PostSerializer
from rest_framework.response import Response


class PostViewset(viewsets.ViewSet):
    def list(self, request: Request):
        queryset = Post.objects.all()
        serializer = PostSerializer(instance=queryset, many=True)
        return Response(data=serializer.data, status=status.HTTP_200_OK)

    def retrieve(self, request: Request, pk=None):
        post = get_object_or_404(Post, pk=pk)

        serializer = PostSerializer(instance=post)

        return Response(data=serializer.data, status=status.HTTP_200_OK)
```     

03. ViewSet을 사용하게 될 경우, URL conf를 직접 디자인할 필요가 없습니다. 리소스를 뷰와 URL에 연결하는 규칙은 Router 클래스를 사용하여, 자동으로 처리될 수 있습니다.    

04. urls.py를 아래와 같이 작성합니다.     
```
from xml.etree.ElementInclude import include
from django.contrib import admin
from django.urls import path
from blog.views import PostViewset
from rest_framework.routers import DefaultRouter

router = DefaultRouter()

router.register("", PostViewset, basename="posts")

urlpatterns = [
    path('admin', admin.site.urls),
    path('posts/', include(router.urls))
]
```     

Reference
=============     
<https://www.django-rest-framework.org/tutorial/6-viewsets-and-routers/>    
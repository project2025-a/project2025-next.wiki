# 📦 공통 응답 형식

## 기본 구조

모든 API는 아래 `ApiResponse<T>` 형태를 따릅니다.

```ts
type ApiResponse<T> =
  | {
      success: true;
      data: T;
      meta?: {
        pagination?: {
          currentPage: number;
          pageSize: number;
          totalPages: number;
          totalItems: number;
          sort?: 'popular' | 'latest';
        };
        httpStatus?: number;
      };
    }
  | {
      success: false;
      msg?: string;
      errorCode?: string;
    };
```

## 응답 형태 예시

### 성공 응답(리스트)
```json
{
  "success": true,
  "data": [
    {
      "log_id": "abc-123",
      "title": "강릉 여행기"
    }
  ],
  "meta": {
    "pagination": {
      "currentPage": 1,
      "pageSize": 12,
      "totalPages": 5,
      "totalItems": 60
    },
    "httpStatus": 200
  }
}
```

### 실패 응답
```json
{
  "success": false,
  "msg": "로그를 찾을 수 없습니다.",
  "errorCode": "LOG.NOT_FOUND"
}
```

## 응답 규칙
 - 모든 응답은 `success` 플래그를 기준으로 분기됨
 - 실패 응답 시 `msg`와 `errorCode`가 포함됨
 - 페이징이 필요한 경우 `meta.pagination` 필드 포함
 - 정렬 기준은 `meta.pagination.sort`에 명시 (`popular`, `latest`)

## 예외 응답 예시 (북마크 상태)
일부 단순 상태 응답은 별도 타입을 사용할 수 있음  
```ts
type BookmarkResponse = {
  success: boolean;
  isBookmark: boolean;
  msg?: string;
};
```
```json
{
  "success": true,
  "isBookmark": false
}
```


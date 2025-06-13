# 📘 로그 API 명세서

## [GET] /api/logs

 - **설명**: 전체 로그 또는 특정 유저의 로그 리스트를 조회
 - **Method**: GET
 - **인증**: 불필요

### 캐싱 정보
- **SSR**: `unstable_cache` 사용  
  - 태그: `cacheTags.logList(params)`, `cacheTags.logListByUser(params)`
- **CSR**: `useLogs()`  
  - 쿼리 키: `logKeys.list(params)` 또는 `logKeys.listByUser(params)`

### Request Query

| Name        | Type   | Required | Description                     |
|-------------|--------|----------|---------------------------------|
| `userId`    | string | No       | 특정 유저의 로그만 조회         |
| `currentPage` | number | No     | 페이지 번호 (기본값: 1)         |
| `pageSize`  | number | No       | 페이지당 항목 수 (기본값: 12)   |
| `sort`      | string | No       | `'latest'` 또는 `'popular'`     |

### Success Response

<details>
<summary>응답 예시</summary>

```json
{
  "success": true,
  "data": [
    {
      "log_id": "abc-123",
      "title": "제목",
      "description": "설명",
      "thumbnail_url": "...",
      "users": {
        "user_id": "user-1",
        "nickname": "홍길동"
      },
      "address": [
        { "country": "대한민국", "city": "서울", "sigungu": "강남구" }
      ]
    }
  ],
  "meta": {
    "pagination": {
      "currentPage": 1,
      "pageSize": 12,
      "totalPages": 5,
      "totalItems": 60
    }
  }
}
```
</details>

## [GET] `/api/logs/bookmark`

- **설명**: 특정 유저가 북마크한 로그 리스트 조회  
- **Method**: GET
- **인증**: 필요

### 캐싱 정보

- **SSR**: `unstable_cache`  
  - 태그: `cacheTags.logBookmarkList(params)`
- **CSR**: `useLogsBookmark()`  
  - 쿼리 키: `logKeys.bookmarkList(params)`

### Request Query

| Name        | Type   | Required | Description                     |
|-------------|--------|----------|---------------------------------|
| `userId`    | string | Yes       | 현재 로그인한 유저 ID           |
| `currentPage` | number | No     | 페이지 번호 (기본값: 1)         |
| `pageSize`  | number | No       | 페이지당 항목 수 (기본값: 12)   |


## [GET] `/api/logs/search`

- **설명**: 키워드/지역 기반 로그 검색  
- **Method**: GET
- **인증**: 불필요

### 캐싱 정보

- **SSR**: `unstable_cache`  
  - 태그: `cacheTags.searchList(params)`
- **CSR**: `useSearchLogs()`
  - 쿼리 키: `searchKeys.list(params)`

### Request Query

| Name        | Type   | Required | Description                   |
|-------------|--------|----------|-------------------------------|
| `keyword`   | string | No       | 제목 또는 장소명 포함 검색     |
| `city`      | string | No       | 시 (예: 서울)                 |
| `sigungu`   | string | No       | 구 (예: 강남구)               |
| `currentPage` | number | No     | 기본값: 1                     |
| `pageSize`  | number | No       | 기본값: 12                    |

## [GET] `/api/log/bookmark/check?logId={logId}`

- **설명**: 특정 로그의 북마크 상태 확인  
- **Method**: GET
- **인증**: 필요

### 캐싱 정보

- SSR: 없음
- CSR: `useLogBookmarkCheck()`  
  - 쿼리 키: `logKeys.bookmarkStatus(logId, userId)`

## [POST] `/api/log/bookmark/check?logId={logId}`

- **설명**: 로그 북마크 등록  
- **Method**: POST
- **인증**: 필요

### 캐시 무효화

- **SSR**: `revalidateTag('log:bookmark:all')`
- **CSR**: `queryClient.invalidateQueries(logKeys.bookmarkStatus(...))`

## [DELETE] `/api/log/bookmark/check?logId={logId}`

- **설명**: 로그 북마크 제거  
- **Method**: DELETE
- **인증**: 필요

### 캐시 무효화

- **SSR**: `revalidateTag('log:bookmark:all')`
- **CSR**: `queryClient.invalidateQueries(logKeys.bookmarkStatus(...))`

## [POST] /api/log

- **설명**: 로그 생성 (이미지 업로드 포함)
- **인증**: 필요
- **Request**: `FormData`

### 캐시 무효화

- **SSR**: 없음
- **CSR**:
  - `queryClient.removeQueries(logKeys.log)`
  - `queryClient.removeQueries(searchKeys.all)`

---

## [DELETE] /api/log/:id

- **설명**: 로그 삭제 및 썸네일/장소 이미지 제거  
- **Method**: DELETE
- **인증**: 필요

### 캐시 무효화

- **SSR**:
  - `revalidateTag(globalTags.logAll)`
  - `revalidateTag(globalTags.logListAll)`
  - `revalidateTag(globalTags.logBookmarkAll)`
  - `revalidateTag(globalTags.placeListAll)`
  - `revalidateTag(globalTags.searchAll)`
- **CSR**:
  - `queryClient.removeQueries(logKeys.log)`
  - `queryClient.removeQueries(placeKeys.place)`
  - `queryClient.removeQueries(searchKeys.all)`

---

## [PUT] /api/log/:id

- **설명**: 로그 수정
- **Method**: PUT
- **인증**: 필요
- **Request**: `FormData`

### 캐시 무효화

- **CSR**:
  - `queryClient.removeQueries(logKeys.log)`
  - `queryClient.removeQueries(placeKeys.place)`
  - `queryClient.removeQueries(searchKeys.all)`

## 참고

- **SSR 태그**는 `cacheTags.XXX(params)` 형태로 정의되어 있음
- **CSR 키**는 `logKeys.XXX(params)` 형태로 구성됨
- 전체 무효화 태그: `globalTags.logAll`, `logBookmarkAll`, `logListAll`, 등

## 관련 TanStack Query 훅

| 훅 이름 | 설명 |
|--------|------|
| `useLogs` | 전체/유저 로그 리스트 |
| `useLogsBookmark` | 북마크 로그 리스트 |
| `useLogBookmarkCheck` | 북마크 상태 확인 |
| `useLogBookmarkMutation` | 북마크 추가/삭제 |
| `useLogCreateMutation` | 로그 생성 |
| `useLogDeleteMutation` | 로그 삭제 |
| `useLogEditMutation` | 로그 수정 |
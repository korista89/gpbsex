# 📸 이미지 관리 가이드

## 🎯 개요
이 폴더는 퀴즈 애플리케이션에서 사용할 고품질 이미지를 관리합니다.
일관성 있고 품질 높은 이미지를 사용하여 학습 효과를 극대화하세요.

## 🖼️ 필요한 이미지

### Easy 모드
1. **bathroom.jpg** - 화장실/손 씻기 장면
2. **hallway.jpg** - 복도 걷기 장면
3. **cafeteria.jpg** - 급식실 식사 장면

### Hard 모드
4. **classroom.jpg** - 교실 수업 장면
5. **greeting.jpg** - 인사하는 장면
6. **conversation.jpg** - 친구와 대화하는 장면

---

## 📦 방법 1: GitHub 저장소에 직접 업로드 (권장)

### 장점
- ✅ 버전 관리 가능
- ✅ 무료, 무제한
- ✅ 빠른 로딩 속도
- ✅ 프로젝트와 함께 관리

### 사용 방법

1. **이미지를 이 폴더에 추가**
   ```bash
   # 이미지 파일을 images/ 폴더에 복사
   cp /path/to/your/image.jpg images/bathroom.jpg
   ```

2. **Git에 추가 및 커밋**
   ```bash
   git add images/
   git commit -m "Add quiz images"
   git push origin main
   ```

3. **GitHub Raw URL 사용**
   ```
   https://raw.githubusercontent.com/[username]/[repository]/main/images/bathroom.jpg
   ```

4. **index.html에서 사용**
   ```javascript
   {
     location: "화장실",
     image: "https://raw.githubusercontent.com/korista89/gpbsex/main/images/bathroom.jpg",
     // ...
   }
   ```

---

## ☁️ 방법 2: Google Drive 활용

### 장점
- ✅ 대용량 저장 가능
- ✅ 쉬운 관리
- ✅ 언제든지 교체 가능

### 사용 방법

1. **Google Drive에 이미지 업로드**
   - drive.google.com 접속
   - "새로 만들기" → "파일 업로드"
   - 이미지 선택 및 업로드

2. **공유 설정 변경**
   - 업로드한 이미지 우클릭 → "공유"
   - "액세스 권한" → "링크가 있는 모든 사용자"로 변경
   - "복사" 버튼 클릭

3. **링크 변환**
   - 원본 링크: `https://drive.google.com/file/d/FILE_ID/view?usp=sharing`
   - 변환 링크: `https://drive.google.com/uc?export=view&id=FILE_ID`

   예시:
   ```
   원본: https://drive.google.com/file/d/1AbCdEfGhIjKlMnOpQrStUvWxYz/view
   변환: https://drive.google.com/uc?export=view&id=1AbCdEfGhIjKlMnOpQrStUvWxYz
   ```

4. **index.html에서 사용**
   ```javascript
   {
     location: "화장실",
     image: "https://drive.google.com/uc?export=view&id=YOUR_FILE_ID",
     // ...
   }
   ```

---

## 🌐 방법 3: 무료 이미지 호스팅 서비스

### ImgBB (권장)

1. **ImgBB 접속**: https://imgbb.com
2. **이미지 업로드** (계정 없이 가능)
3. **"직접 링크" 복사**
4. index.html에 적용

### Imgur

1. **Imgur 접속**: https://imgur.com
2. **"New post" 클릭**
3. **이미지 업로드**
4. 업로드된 이미지 우클릭 → "이미지 주소 복사"
5. index.html에 적용

---

## 🎨 방법 4: 무료 고품질 이미지 소스 사이트

### Unsplash (추천 - 최고 품질)

1. **Unsplash 접속**: https://unsplash.com
2. **검색 키워드**:
   - "classroom student" (교실)
   - "washing hands child" (손 씻기)
   - "school hallway" (복도)
   - "school cafeteria" (급식실)
   - "children greeting" (인사)
   - "kids talking" (대화)

3. **이미지 다운로드**:
   - 마음에 드는 이미지 클릭
   - "Download free" 버튼 클릭
   - 크기 선택 (Medium 또는 Large 권장)

4. **직접 링크 사용** (옵션):
   - 이미지 URL: `https://images.unsplash.com/photo-xxx?w=800&q=80`
   - 이미지 페이지에서 "Share" → "Copy link" 후 URL 패턴 분석

### Pexels

1. **Pexels 접속**: https://www.pexels.com
2. **동일한 키워드로 검색**
3. **"Download" 버튼으로 다운로드**
4. GitHub 또는 다른 호스팅 방법 사용

### Pixabay

1. **Pixabay 접속**: https://pixabay.com
2. **무료 이미지 검색 및 다운로드**
3. **상업적 사용 가능** (대부분)

---

## 🎭 방법 5: 일관성 있는 일러스트레이션 사용

### unDraw (추천 - 일관성 높음)

1. **unDraw 접속**: https://undraw.co/illustrations
2. **검색 키워드**:
   - "education"
   - "school"
   - "learning"

3. **색상 커스터마이징**:
   - 상단의 색상 선택기로 경은학교 색상(`#00897B`) 적용
   - 모든 일러스트가 동일한 색상으로 통일

4. **SVG 다운로드**:
   - "Download" 버튼 클릭
   - SVG 형식으로 다운로드

5. **PNG 변환** (필요시):
   - https://cloudconvert.com/svg-to-png 사용
   - 고해상도로 변환 (1200px 이상)

### Storyset

1. **Storyset 접속**: https://storyset.com
2. **"Education" 카테고리 선택**
3. **스타일 선택** (Flat, Outline 등)
4. **무료 다운로드** (Attribution 필요)

---

## 🔧 index.html 적용 방법

### 1. 이미지 URL 교체

`index.html` 파일에서 아래 부분을 찾아 수정:

```javascript
const quizData = {
  easy: [
    {
      location: "화장실",
      image: "YOUR_IMAGE_URL_HERE",  // ← 여기에 이미지 URL 입력
      question: "화장실을 사용한 후에는?",
      // ...
    }
  ]
};
```

### 2. 여러 이미지 일괄 적용

코드 상단에 이미지 URL 모음 생성:

```javascript
// 이미지 URL 중앙 관리
const IMAGE_URLS = {
  bathroom: "https://...",
  hallway: "https://...",
  cafeteria: "https://...",
  classroom: "https://...",
  greeting: "https://...",
  conversation: "https://..."
};

// 사용 예시
const quizData = {
  easy: [
    {
      location: "화장실",
      image: IMAGE_URLS.bathroom,
      // ...
    }
  ]
};
```

---

## 📐 이미지 품질 권장 사항

### 해상도
- **최소**: 800 x 600px
- **권장**: 1200 x 900px 이상
- **최대**: 1920 x 1440px

### 파일 형식
- **JPG**: 사진류 (파일 크기 작음)
- **PNG**: 투명 배경, 일러스트 (품질 높음)
- **WebP**: 최신 형식 (용량 작고 품질 좋음)

### 파일 크기
- **최적**: 100KB - 500KB per image
- **최대**: 1MB 이하 권장

### 종횡비
- **권장**: 4:3 또는 16:9
- **컨테이너**: 자동으로 비율 맞춤 (`object-fit: contain`)

---

## 🎨 일관성 유지 팁

### 1. 동일한 소스 사용
- 모든 이미지를 한 곳에서 가져오기 (Unsplash만, unDraw만 등)

### 2. 스타일 통일
- 사진 스타일: 모두 실사 또는 모두 일러스트
- 색감 통일: 밝은 톤 또는 따뜻한 톤으로 통일

### 3. 색상 필터 적용
- CSS 필터로 통일감 부여:
```css
.image-container img {
  filter: brightness(1.05) contrast(1.1);
}
```

---

## 🚀 빠른 시작 예시

### Unsplash 직접 링크 예시
```javascript
const IMAGE_URLS = {
  // Unsplash 고품질 이미지 (예시 - 실제 ID는 검색 후 교체)
  bathroom: "https://images.unsplash.com/photo-1584820927498-cfe5211fd8bf?w=800&q=80",
  hallway: "https://images.unsplash.com/photo-1581579438747-1dc8d17bbce4?w=800&q=80",
  cafeteria: "https://images.unsplash.com/photo-1567521464027-f127ff144326?w=800&q=80",
  classroom: "https://images.unsplash.com/photo-1503676260728-1c00da094a0b?w=800&q=80",
  greeting: "https://images.unsplash.com/photo-1544776193-352d25ca82cd?w=800&q=80",
  conversation: "https://images.unsplash.com/photo-1517677129300-07b130802f46?w=800&q=80"
};
```

---

## 📞 문제 해결

### Q: 이미지가 로딩되지 않아요
- ✅ URL이 올바른지 확인
- ✅ HTTPS 링크인지 확인
- ✅ 공유 설정이 "공개"인지 확인 (Google Drive)
- ✅ 브라우저 콘솔에서 에러 확인 (F12)

### Q: 이미지 품질이 낮아요
- ✅ 고해상도 이미지 사용 (1200px 이상)
- ✅ Unsplash에서 `?w=1200&q=90` 파라미터 추가
- ✅ 압축률 조정

### Q: 로딩이 느려요
- ✅ 이미지 크기 최적화 (500KB 이하)
- ✅ WebP 형식 사용
- ✅ CDN 서비스 사용 (GitHub, ImgBB)

---

## 📚 참고 자료

- [Unsplash](https://unsplash.com) - 최고 품질 무료 사진
- [Pexels](https://www.pexels.com) - 고품질 무료 스톡 사진
- [unDraw](https://undraw.co) - 일관성 있는 무료 일러스트
- [Freepik](https://www.freepik.com) - 다양한 일러스트 (일부 유료)
- [ImgBB](https://imgbb.com) - 무료 이미지 호스팅
- [CloudConvert](https://cloudconvert.com) - 이미지 형식 변환

---

## ✨ 추천 워크플로우

1. **Unsplash에서 고품질 이미지 6개 선택**
2. **다운로드 (Large 사이즈)**
3. **이미지 이름 변경** (bathroom.jpg, hallway.jpg 등)
4. **ImgBB 또는 GitHub에 업로드**
5. **직접 링크 복사**
6. **index.html에 적용**
7. **테스트 및 확인**

이 방법으로 일관성 있고 고품질의 이미지를 빠르게 적용할 수 있습니다! 🎉

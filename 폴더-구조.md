<html><head></head><body><h1>📂 프로젝트 폴더 구조</h1>
<blockquote>
<p><code>src/main/java/com/closetnangam/be</code> 패키지 기준 · Spring Boot 3.5 / Java 21</p>
</blockquote>
<hr>
<h2>전체 구조 개요</h2>
<pre><code>com.closetnangam.be
├── domain/     ← 비즈니스 기능별 도메인 (핵심 코드)
│   ├── user/
│   ├── clothes/
│   ├── outfit/
│   ├── purchase/
│   ├── feed/
│   └── ai/
├── global/     ← 전체 공통 코드 (인증, 설정, 예외처리 등)
│   ├── auth/
│   ├── config/
│   ├── common/
│   └── external/
└── ClosetnangamBeApplication.java
</code></pre>
<p>각 도메인은 아래 패턴으로 구성됩니다.</p>
<pre><code>도메인명/
├── controller/   ← HTTP 요청을 받는 곳
├── service/      ← 비즈니스 로직이 실행되는 곳
├── repository/   ← DB에 쿼리를 날리는 곳
├── entity/       ← DB 테이블과 1:1 매핑되는 클래스
└── dto/
    ├── request/  ← FE → BE 요청 데이터 형식
    └── response/ ← BE → FE 응답 데이터 형식
</code></pre>
<hr>
<h2>domain/</h2>
<h3>👤 user/ — 회원 정보 관리</h3>
<blockquote>
<p>관련 테이블: <code>users</code>, <code>user_profiles</code>, <code>user_accounts</code>, <code>user_style_preferences</code>, <code>user_terms_agreements</code></p>
</blockquote>
<pre><code>user/
├── controller/
│   └── UserController.java          ← GET·PUT /api/users/me, DELETE 회원탈퇴
├── service/
│   └── UserService.java             ← 회원 조회·수정·탈퇴 로직
├── repository/
│   ├── UserRepository.java          ← users 테이블 쿼리
│   ├── UserProfileRepository.java   ← user_profiles 테이블 쿼리
│   └── UserAccountRepository.java   ← 소셜 계정 연결 정보 쿼리
├── entity/
│   ├── User.java                    ← users · nickname, gender, birth_date
│   ├── UserAccount.java             ← user_accounts · KAKAO/GOOGLE/NAVER provider
│   ├── UserProfile.java             ← user_profiles · 상세 프로필
│   ├── UserStylePreference.java     ← user_style_preferences · 온보딩 취향
│   └── UserTermsAgreement.java      ← user_terms_agreements · 약관 동의 기록
└── dto/
    ├── request/UserUpdateRequest.java   ← 닉네임·성별 수정 요청 바디
    └── response/UserResponse.java       ← 사용자 정보 응답 바디
</code></pre>
<hr>
<h3>👗 clothes/ — 옷장 관리</h3>
<blockquote>
<p>관련 테이블: <code>clothes</code>, <code>clothes_images</code>, <code>clothes_style_tags</code>, <code>external_products</code></p>
</blockquote>
<pre><code>clothes/
├── controller/
│   └── ClothesController.java            ← GET·POST /api/clothes, GET·PUT·DELETE /{id}
├── service/
│   └── ClothesService.java               ← 옷 등록·수정·삭제, 미보유→보유 전환 로직
├── repository/
│   ├── ClothesRepository.java            ← clothes 테이블 쿼리
│   ├── ClothesImageRepository.java       ← clothes_images 테이블 쿼리
│   └── ExternalProductRepository.java    ← external_products 테이블 쿼리
├── entity/
│   ├── Clothes.java                      ← clothes · category, type, color, style
│   ├── ClothesImage.java                 ← clothes_images · S3 이미지 URL
│   ├── ClothesStyleTag.java              ← clothes_style_tags · clothes ↔ style_tags 중간 테이블
│   └── ExternalProduct.java              ← external_products · 미보유 추천 옷 (네이버쇼핑)
└── dto/
    ├── request/ClothesCreateRequest.java     ← 옷 등록 요청
    ├── request/ClothesUpdateRequest.java     ← 옷 수정 요청
    ├── response/ClothesResponse.java         ← 옷 정보 응답
    └── response/ExternalProductResponse.java ← 미보유 옷 응답
</code></pre>
<hr>
<h3>👔 outfit/ — 코디 관리</h3>
<blockquote>
<p>관련 테이블: <code>outfits</code>, <code>outfit_items</code></p>
</blockquote>
<pre><code>outfit/
├── controller/
│   └── OutfitController.java        ← GET·POST /api/outfits, GET·PUT·DELETE /{id}
├── service/
│   └── OutfitService.java           ← 코디 저장·수정·삭제, 추천 코디→개인 코디 저장
├── repository/
│   ├── OutfitRepository.java        ← outfits 테이블 쿼리
│   └── OutfitItemRepository.java    ← outfit_items 테이블 쿼리
├── entity/
│   ├── Outfit.java                  ← outfits · 이름, 설명, 공개여부
│   └── OutfitItem.java              ← outfit_items · outfit ↔ clothes 중간 테이블
└── dto/
    ├── request/OutfitCreateRequest.java  ← 코디 저장 요청
    └── response/OutfitResponse.java      ← 코디 정보 응답
</code></pre>
<hr>
<h3>🛍️ purchase/ — 구매내역 기반 옷 등록</h3>
<blockquote>
<p>관련 테이블: <code>purchase_imports</code>, <code>purchase_import_items</code></p>
</blockquote>
<pre><code>purchase/
├── controller/
│   └── PurchaseController.java               ← POST /api/purchases/import, GET 결과조회, POST confirm
├── service/
│   └── PurchaseService.java                  ← 이미지 업로드, AI 추출 요청, 옷장 저장 로직
├── repository/
│   ├── PurchaseImportRepository.java         ← purchase_imports 테이블 쿼리
│   └── PurchaseImportItemRepository.java     ← purchase_import_items 테이블 쿼리
├── entity/
│   ├── PurchaseImport.java                   ← purchase_imports · status: PENDING → COMPLETED
│   └── PurchaseImportItem.java               ← purchase_import_items · 추출된 개별 상품 정보
└── dto/
    ├── request/PurchaseImportRequest.java    ← 구매내역 업로드 요청
    └── response/PurchaseImportResponse.java  ← 추출 결과 응답
</code></pre>
<hr>
<h3>📰 feed/ — 커뮤니티 피드</h3>
<blockquote>
<p>관련 테이블: <code>feed_posts</code>, <code>feed_post_items</code>, <code>feed_post_likes</code>, <code>feed_comments</code></p>
</blockquote>
<pre><code>feed/
├── controller/
│   └── FeedController.java              ← GET·POST /api/feeds, 좋아요·댓글 API
├── service/
│   └── FeedService.java                 ← 피드 등록·조회·삭제, 좋아요·댓글 처리
├── repository/
│   ├── FeedPostRepository.java          ← feed_posts 테이블 쿼리
│   ├── FeedPostLikeRepository.java      ← feed_post_likes 테이블 쿼리
│   └── FeedCommentRepository.java       ← feed_comments 테이블 쿼리
├── entity/
│   ├── FeedPost.java                    ← feed_posts · visibility: PUBLIC/PRIVATE
│   ├── FeedPostItem.java                ← feed_post_items · 피드 속 개별 옷
│   ├── FeedPostLike.java                ← feed_post_likes · 누가 어떤 피드에 좋아요
│   └── FeedComment.java                 ← feed_comments · 댓글
└── dto/
    ├── request/FeedCreateRequest.java       ← 피드 업로드 요청
    ├── request/FeedCommentRequest.java      ← 댓글 작성 요청
    ├── response/FeedResponse.java           ← 피드 정보 응답
    └── response/FeedCommentResponse.java    ← 댓글 응답
</code></pre>
<hr>
<h3>🤖 ai/ — AI 의류 판별</h3>
<blockquote>
<p>관련 테이블: <code>clothing_ai_photo</code></p>
</blockquote>
<pre><code>ai/
├── controller/
│   └── AiController.java                  ← POST /api/ai/analyze · 옷 사진 분석 요청
├── service/
│   └── AiService.java                     ← Gemini API 호출, 카테고리·색상·스타일 판별
├── repository/
│   └── ClothingAiPhotoRepository.java     ← clothing_ai_photo 테이블 쿼리
├── entity/
│   └── ClothingAiPhoto.java               ← clothing_ai_photo · status: TEMP → clothes로 확정
└── dto/
    ├── request/AiAnalyzeRequest.java      ← 분석 요청 바디
    └── response/AiAnalyzeResponse.java    ← 판별 결과 응답
</code></pre>
<hr>
<h2>global/</h2>
<h3>🔐 auth/ — 인증 처리</h3>
<pre><code>auth/
├── jwt/
│   ├── JwtTokenProvider.java          ← access·refresh token 생성 / 검증 / 파싱
│   └── JwtAuthenticationFilter.java   ← 모든 요청에서 JWT 검사 · 유효하면 인증, 아니면 401
└── oauth/
    ├── OAuth2UserService.java         ← 로그인 후 사용자 DB 저장·조회, 신규/기존 분기
    └── OAuth2SuccessHandler.java      ← 로그인 성공 시 JWT 발급 후 FE로 리다이렉트
</code></pre>
<hr>
<h3>⚙️ config/ — 전체 설정</h3>
<pre><code>config/
├── SecurityConfig.java    ← Spring Security · URL 인증 규칙, OAuth2 연결
├── RedisConfig.java       ← Redis 연결 · Refresh Token 저장소
└── SwaggerConfig.java     ← Swagger UI 설정 · /swagger-ui/index.html
</code></pre>
<hr>
<h3>🛠️ common/ — 공통 유틸</h3>
<pre><code>common/
├── entity/
│   └── BaseEntity.java                    ← 모든 Entity가 상속 · createdAt / updatedAt 자동 관리
├── response/
│   ├── ApiResponse.java                   ← 통일 응답 형식 { "success": true, "data": {...} }
│   └── ErrorResponse.java                 ← 오류 응답 형식 { "success": false, "message": "..." }
└── exception/
    ├── GlobalExceptionHandler.java        ← @ControllerAdvice · 전체 예외 한 곳에서 처리
    └── CustomException.java               ← 비즈니스 커스텀 예외 (예: ClothesNotFoundException)
</code></pre>
<hr>
<h3>🌐 external/ — 외부 API 연동</h3>
<pre><code>external/
├── gemini/
│   └── GeminiService.java           ← Google Gemini API · 옷 이미지 분석, AI 추천 설명 생성
├── naver/
│   └── NaverShoppingService.java    ← 네이버 쇼핑 API · 유사 상품 검색
└── weather/
    └── WeatherService.java          ← OpenWeather API · 날씨·체감온도 조회
</code></pre>
<hr>
<h2>한눈에 요약</h2>

패키지 | 관련 ERD 테이블 | 역할
-- | -- | --
domain/user | users, user_profiles, user_accounts, user_style_preferences, user_terms_agreements | 회원 정보 관리
domain/clothes | clothes, clothes_images, clothes_style_tags, external_products | 옷장 관리
domain/outfit | outfits, outfit_items | 코디 관리
domain/purchase | purchase_imports, purchase_import_items | 구매내역 기반 옷 등록
domain/feed | feed_posts, feed_post_items, feed_post_likes, feed_comments | 커뮤니티 피드
domain/ai | clothing_ai_photo | AI 의류 판별
global/auth | — | JWT, OAuth2 인증
global/config | — | 전체 설정
global/common | — | 공통 응답·예외 처리
global/external | — | 외부 API 연동

</body></html><html><head></head><body><h1>📂 프로젝트 폴더 구조</h1>
<blockquote>
<p><code>src/main/java/com/closetnangam/be</code> 패키지 기준 · Spring Boot 3.5 / Java 21</p>
</blockquote>
<hr>
<h2>전체 구조 개요</h2>
<pre><code>com.closetnangam.be
├── domain/     ← 비즈니스 기능별 도메인 (핵심 코드)
│   ├── user/
│   ├── clothes/
│   ├── outfit/
│   ├── purchase/
│   ├── feed/
│   └── ai/
├── global/     ← 전체 공통 코드 (인증, 설정, 예외처리 등)
│   ├── auth/
│   ├── config/
│   ├── common/
│   └── external/
└── ClosetnangamBeApplication.java
</code></pre>
<p>각 도메인은 아래 패턴으로 구성됩니다.</p>
<pre><code>도메인명/
├── controller/   ← HTTP 요청을 받는 곳
├── service/      ← 비즈니스 로직이 실행되는 곳
├── repository/   ← DB에 쿼리를 날리는 곳
├── entity/       ← DB 테이블과 1:1 매핑되는 클래스
└── dto/
    ├── request/  ← FE → BE 요청 데이터 형식
    └── response/ ← BE → FE 응답 데이터 형식
</code></pre>
<hr>
<h2>domain/</h2>
<h3>👤 user/ — 회원 정보 관리</h3>
<blockquote>
<p>관련 테이블: <code>users</code>, <code>user_profiles</code>, <code>user_accounts</code>, <code>user_style_preferences</code>, <code>user_terms_agreements</code></p>
</blockquote>
<pre><code>user/
├── controller/
│   └── UserController.java          ← GET·PUT /api/users/me, DELETE 회원탈퇴
├── service/
│   └── UserService.java             ← 회원 조회·수정·탈퇴 로직
├── repository/
│   ├── UserRepository.java          ← users 테이블 쿼리
│   ├── UserProfileRepository.java   ← user_profiles 테이블 쿼리
│   └── UserAccountRepository.java   ← 소셜 계정 연결 정보 쿼리
├── entity/
│   ├── User.java                    ← users · nickname, gender, birth_date
│   ├── UserAccount.java             ← user_accounts · KAKAO/GOOGLE/NAVER provider
│   ├── UserProfile.java             ← user_profiles · 상세 프로필
│   ├── UserStylePreference.java     ← user_style_preferences · 온보딩 취향
│   └── UserTermsAgreement.java      ← user_terms_agreements · 약관 동의 기록
└── dto/
    ├── request/UserUpdateRequest.java   ← 닉네임·성별 수정 요청 바디
    └── response/UserResponse.java       ← 사용자 정보 응답 바디
</code></pre>
<hr>
<h3>👗 clothes/ — 옷장 관리</h3>
<blockquote>
<p>관련 테이블: <code>clothes</code>, <code>clothes_images</code>, <code>clothes_style_tags</code>, <code>external_products</code></p>
</blockquote>
<pre><code>clothes/
├── controller/
│   └── ClothesController.java            ← GET·POST /api/clothes, GET·PUT·DELETE /{id}
├── service/
│   └── ClothesService.java               ← 옷 등록·수정·삭제, 미보유→보유 전환 로직
├── repository/
│   ├── ClothesRepository.java            ← clothes 테이블 쿼리
│   ├── ClothesImageRepository.java       ← clothes_images 테이블 쿼리
│   └── ExternalProductRepository.java    ← external_products 테이블 쿼리
├── entity/
│   ├── Clothes.java                      ← clothes · category, type, color, style
│   ├── ClothesImage.java                 ← clothes_images · S3 이미지 URL
│   ├── ClothesStyleTag.java              ← clothes_style_tags · clothes ↔ style_tags 중간 테이블
│   └── ExternalProduct.java              ← external_products · 미보유 추천 옷 (네이버쇼핑)
└── dto/
    ├── request/ClothesCreateRequest.java     ← 옷 등록 요청
    ├── request/ClothesUpdateRequest.java     ← 옷 수정 요청
    ├── response/ClothesResponse.java         ← 옷 정보 응답
    └── response/ExternalProductResponse.java ← 미보유 옷 응답
</code></pre>
<hr>
<h3>👔 outfit/ — 코디 관리</h3>
<blockquote>
<p>관련 테이블: <code>outfits</code>, <code>outfit_items</code></p>
</blockquote>
<pre><code>outfit/
├── controller/
│   └── OutfitController.java        ← GET·POST /api/outfits, GET·PUT·DELETE /{id}
├── service/
│   └── OutfitService.java           ← 코디 저장·수정·삭제, 추천 코디→개인 코디 저장
├── repository/
│   ├── OutfitRepository.java        ← outfits 테이블 쿼리
│   └── OutfitItemRepository.java    ← outfit_items 테이블 쿼리
├── entity/
│   ├── Outfit.java                  ← outfits · 이름, 설명, 공개여부
│   └── OutfitItem.java              ← outfit_items · outfit ↔ clothes 중간 테이블
└── dto/
    ├── request/OutfitCreateRequest.java  ← 코디 저장 요청
    └── response/OutfitResponse.java      ← 코디 정보 응답
</code></pre>
<hr>
<h3>🛍️ purchase/ — 구매내역 기반 옷 등록</h3>
<blockquote>
<p>관련 테이블: <code>purchase_imports</code>, <code>purchase_import_items</code></p>
</blockquote>
<pre><code>purchase/
├── controller/
│   └── PurchaseController.java               ← POST /api/purchases/import, GET 결과조회, POST confirm
├── service/
│   └── PurchaseService.java                  ← 이미지 업로드, AI 추출 요청, 옷장 저장 로직
├── repository/
│   ├── PurchaseImportRepository.java         ← purchase_imports 테이블 쿼리
│   └── PurchaseImportItemRepository.java     ← purchase_import_items 테이블 쿼리
├── entity/
│   ├── PurchaseImport.java                   ← purchase_imports · status: PENDING → COMPLETED
│   └── PurchaseImportItem.java               ← purchase_import_items · 추출된 개별 상품 정보
└── dto/
    ├── request/PurchaseImportRequest.java    ← 구매내역 업로드 요청
    └── response/PurchaseImportResponse.java  ← 추출 결과 응답
</code></pre>
<hr>
<h3>📰 feed/ — 커뮤니티 피드</h3>
<blockquote>
<p>관련 테이블: <code>feed_posts</code>, <code>feed_post_items</code>, <code>feed_post_likes</code>, <code>feed_comments</code></p>
</blockquote>
<pre><code>feed/
├── controller/
│   └── FeedController.java              ← GET·POST /api/feeds, 좋아요·댓글 API
├── service/
│   └── FeedService.java                 ← 피드 등록·조회·삭제, 좋아요·댓글 처리
├── repository/
│   ├── FeedPostRepository.java          ← feed_posts 테이블 쿼리
│   ├── FeedPostLikeRepository.java      ← feed_post_likes 테이블 쿼리
│   └── FeedCommentRepository.java       ← feed_comments 테이블 쿼리
├── entity/
│   ├── FeedPost.java                    ← feed_posts · visibility: PUBLIC/PRIVATE
│   ├── FeedPostItem.java                ← feed_post_items · 피드 속 개별 옷
│   ├── FeedPostLike.java                ← feed_post_likes · 누가 어떤 피드에 좋아요
│   └── FeedComment.java                 ← feed_comments · 댓글
└── dto/
    ├── request/FeedCreateRequest.java       ← 피드 업로드 요청
    ├── request/FeedCommentRequest.java      ← 댓글 작성 요청
    ├── response/FeedResponse.java           ← 피드 정보 응답
    └── response/FeedCommentResponse.java    ← 댓글 응답
</code></pre>
<hr>
<h3>🤖 ai/ — AI 의류 판별</h3>
<blockquote>
<p>관련 테이블: <code>clothing_ai_photo</code></p>
</blockquote>
<pre><code>ai/
├── controller/
│   └── AiController.java                  ← POST /api/ai/analyze · 옷 사진 분석 요청
├── service/
│   └── AiService.java                     ← Gemini API 호출, 카테고리·색상·스타일 판별
├── repository/
│   └── ClothingAiPhotoRepository.java     ← clothing_ai_photo 테이블 쿼리
├── entity/
│   └── ClothingAiPhoto.java               ← clothing_ai_photo · status: TEMP → clothes로 확정
└── dto/
    ├── request/AiAnalyzeRequest.java      ← 분석 요청 바디
    └── response/AiAnalyzeResponse.java    ← 판별 결과 응답
</code></pre>
<hr>
<h2>global/</h2>
<h3>🔐 auth/ — 인증 처리</h3>
<pre><code>auth/
├── jwt/
│   ├── JwtTokenProvider.java          ← access·refresh token 생성 / 검증 / 파싱
│   └── JwtAuthenticationFilter.java   ← 모든 요청에서 JWT 검사 · 유효하면 인증, 아니면 401
└── oauth/
    ├── OAuth2UserService.java         ← 로그인 후 사용자 DB 저장·조회, 신규/기존 분기
    └── OAuth2SuccessHandler.java      ← 로그인 성공 시 JWT 발급 후 FE로 리다이렉트
</code></pre>
<hr>
<h3>⚙️ config/ — 전체 설정</h3>
<pre><code>config/
├── SecurityConfig.java    ← Spring Security · URL 인증 규칙, OAuth2 연결
├── RedisConfig.java       ← Redis 연결 · Refresh Token 저장소
└── SwaggerConfig.java     ← Swagger UI 설정 · /swagger-ui/index.html
</code></pre>
<hr>
<h3>🛠️ common/ — 공통 유틸</h3>
<pre><code>common/
├── entity/
│   └── BaseEntity.java                    ← 모든 Entity가 상속 · createdAt / updatedAt 자동 관리
├── response/
│   ├── ApiResponse.java                   ← 통일 응답 형식 { "success": true, "data": {...} }
│   └── ErrorResponse.java                 ← 오류 응답 형식 { "success": false, "message": "..." }
└── exception/
    ├── GlobalExceptionHandler.java        ← @ControllerAdvice · 전체 예외 한 곳에서 처리
    └── CustomException.java               ← 비즈니스 커스텀 예외 (예: ClothesNotFoundException)
</code></pre>
<hr>
<h3>🌐 external/ — 외부 API 연동</h3>
<pre><code>external/
├── gemini/
│   └── GeminiService.java           ← Google Gemini API · 옷 이미지 분석, AI 추천 설명 생성
├── naver/
│   └── NaverShoppingService.java    ← 네이버 쇼핑 API · 유사 상품 검색
└── weather/
    └── WeatherService.java          ← OpenWeather API · 날씨·체감온도 조회
</code></pre>
<hr>
<h2>한눈에 요약</h2>

패키지 | 관련 ERD 테이블 | 역할
-- | -- | --
domain/user | users, user_profiles, user_accounts, user_style_preferences, user_terms_agreements | 회원 정보 관리
domain/clothes | clothes, clothes_images, clothes_style_tags, external_products | 옷장 관리
domain/outfit | outfits, outfit_items | 코디 관리
domain/purchase | purchase_imports, purchase_import_items | 구매내역 기반 옷 등록
domain/feed | feed_posts, feed_post_items, feed_post_likes, feed_comments | 커뮤니티 피드
domain/ai | clothing_ai_photo | AI 의류 판별
global/auth | — | JWT, OAuth2 인증
global/config | — | 전체 설정
global/common | — | 공통 응답·예외 처리
global/external | — | 외부 API 연동

</body></html>
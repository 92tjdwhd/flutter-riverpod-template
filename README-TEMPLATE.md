# Flutter Riverpod + Clean Architecture 템플릿

이 템플릿은 Flutter Riverpod + Clean Architecture 기반의 프로젝트를 빠르게 시작할 수 있도록 설계되었습니다.

## 🚀 사용 방법

### 1. 자동 생성 스크립트 사용
```bash
~/create_flutter_project.sh "my_awesome_app" "com.example.myapp" "com.example.myapp"
```

### 2. 수동 생성
```bash
# 템플릿 복사
cp -r ~/.git-templates/flutter-riverpod-clean-architecture my_new_project
cd my_new_project

# Git 초기화
rm -rf .git
git init

# 패키지명 변경 (필요시)
# find . -name "*.dart" -exec sed -i '' "s/com.ideaware.mobipartylink/your.package.name/g" {} \;

# 초기 커밋
git add .
git commit -m "feat: 초기 프로젝트 설정"
```

## 📦 포함된 기능

- ✅ **Flutter Riverpod** 상태 관리
- ✅ **Clean Architecture** 패턴
- ✅ **Repository Pattern** 구현
- ✅ **UseCase Pattern** 구현
- ✅ **Error Handling** (Result 패턴)
- ✅ **Code Generation** (Freezed, JSON)
- ✅ **Testing** 구조
- ✅ **Android SDK 35** 지원
- ✅ **iOS 15.0+** 지원
- ✅ **Cursor Rules** 포함
- ✅ **Material 3** 디자인

## 🔧 설정

- **Android**: API 21+ → 35
- **iOS**: 15.0+
- **Gradle**: 8.4
- **Kotlin**: 1.9.10
- **Java**: 11

## 📁 구조

```
lib/
├── core/                    # 핵심 기능
│   ├── di/                 # 의존성 주입
│   ├── error/              # 에러 처리
│   ├── network/            # 네트워크
│   └── ...
├── features/               # 기능별 모듈
│   └── feature_name/
│       ├── data/           # 데이터 계층
│       ├── domain/         # 도메인 계층
│       └── presentation/   # 프레젠테이션 계층
└── shared/                 # 공유 컴포넌트
```

## 🎯 다음 단계

1. `flutter pub get` 실행
2. `flutter packages pub run build_runner build` 실행
3. `flutter run` 실행
4. 새로운 기능 개발 시작!

## 📝 업데이트

템플릿을 최신 상태로 유지하려면:
```bash
cd ~/.git-templates/flutter-riverpod-clean-architecture
git pull origin main
```

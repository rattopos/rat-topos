---
title: Abstract nonsense
aliases:
tags:
  - philosopy-of-math
up:
stage: seeding
date: 2026-12-04 12:26:08
lastmod: 2026-12-04 12:27:18
draft: true
---
노먼 스틴로드(Norman Steenrod)가 처음 사용하고 대중화한 "abstract nonsense(추상적 헛소리/난센스)"라는 표현은, 현대 수학에서 **범주론(Category Theory)이나 호몰로지 대수학(Homological Algebra)을 이용해 원소의 구체적인 계산 없이 화살표(사상)와 가환 도식(commutative diagram)의 성질만으로 정리를 증명하는 기법**을 가리키는 애정 어린 반어적(self-deprecating) 속어입니다.

이 용어가 탄생한 배경과 수학적 의미는 다음과 같습니다.

### 1. 유래와 맥락

1940~50년대 노먼 스틴로드와 사무엘 에일렌베르크(Samuel Eilenberg)가 대수적 위상수학을 공리화하면서 범주론적 방법론을 본격적으로 도입했습니다. 당시 대상을 구체적인 방정식이나 집합의 원소로 쪼개어 계산하던 고전적인 방식과 달리, 이들의 증명은 수많은 화살표와 도식 추격(diagram chasing)으로 이루어져 있었습니다.

스틴로드는 이처럼 구체적인 알맹이(원소)는 보지 않고 화살표들의 형식적·추상적 관계만 가지고 결론을 이끌어내는 스타일을 가리켜 스스로 "general abstract nonsense"라고 불렀습니다. 이는 멸칭이 아니라, **방대한 계산을 건너뛰고 본질적인 구조만으로 증명을 끝내버리는 범주론적 사고방식의 위력과 우아함**을 유머러스하게 표현한 말입니다.

### 2. 수학적 핵심 의미

수학자가 어떤 정리를 두고 *"이 부분은 abstract nonsense로 바로 나온다"*고 말할 때, 이는 구체적으로 다음을 뜻합니다.

- **원소 수준의 계산 생략 (Element-free proof):** 집합의 원소 $x$를 하나 잡아서 $f(x)$가 어떻고 저떻고 따지는 대신, 사상(morphism)들의 합성과 보편 성질(universal property)만으로 증명을 완결한다는 뜻입니다.
    
- **화살표와 도식 추격 (Diagram Chasing):** 뱀 보조정리(Snake Lemma)나 5-보조정리(Five Lemma), 요네다 보조정리(Yoneda Lemma)처럼 도식의 가환성과 완전열(exact sequence)의 형식적 성질만 기계적으로 따라가면 자동으로 성립하는 논증을 가리킵니다.
    
- **앞선 "up to isomorphism" 논의와의 연결:** 앞서 이야기한 보편 성질(Universal Property)을 이용해 "두 대상 사이에 유일한 동형사상이 존재한다"고 증명하는 과정이 바로 전형적인 _abstract nonsense_의 대표 사례입니다. 대상의 내부 구현(집합론적 원소)을 전혀 모른 채 오직 외부와 맺는 화살표들의 관계만으로 동형임을 증명해 버리기 때문입니다.
    

요약하자면, 스틴로드의 _abstract nonsense_는 "구체적인 대상의 성질이 아니라, 그 대상이 놓인 맥락(범주)과 관계의 형식적 구조만으로 증명을 해결하는 고도로 추상화된 범주론적 논증"을 뜻합니다.
---
name: sources-catalog
description: "Каталог источников для дайджестов: единый справочник источников всех направлений с тегами тематик, приоритетами и статусами. Читать при сборе новостей и кандидатов на перевод."
---

# Каталог источников для дайджестов

Единый справочник источников для всех направлений дайджестов. Каждый источник помечен тегами тематик.

Обновлён: 2026-09-17 (ревизия дайджестов, см. секцию «Ревизия 2026-09-17» в конце файла; предыдущая пометка — май 2026).

## Теги тематик

| Тег | Описание |
|-----|----------|
| `ai` | Искусственный интеллект, ML, LLM, генеративный AI |
| `ai-tools` | AI-агенты, промпт-инжиниринг, новые AI-инструменты, возможности моделей |
| `k8s` | Kubernetes, контейнеры, cloud-native, CNCF |
| `devops` | DevOps, CI/CD, SRE, платформенная инженерия |
| `cloud` | Облачные технологии, IaaS/PaaS/SaaS |
| `security` | Кибербезопасность, ИБ |
| `data` | Data Engineering, базы данных, аналитика, стриминг, data-платформы |
| `general` | Общие технологические СМИ (покрывают все темы) |

## Приоритеты

| Приоритет | Описание | Частота проверки |
|-----------|----------|------------------|
| **P1** | Ключевые — всегда в дайджесте | Каждый выпуск |
| **P2** | Важные — проверять регулярно | Каждый выпуск |
| **P3** | Дополнительные — по необходимости | Выборочно |

## Как использовать теги

Оркестратор фильтрует источники по тегу направления дайджеста и передаёт ресёрчеру списком (команда одна — `/ai-digest`, направление задаётся аргументом или шагом 2 wizard'а; `/ai-tools-digest` — та же команда с предустановленным направлением):
- `/ai-digest ai …` → источники с тегом `ai`
- `/ai-tools-digest …` → источники с тегом `ai-tools`
- `/ai-digest k8s …` → источники с тегом `k8s`
- `/ai-digest data …` → источники с тегом `data` (из `sources-catalog-data.md`)
- Источники с тегом `general` включаются во все дайджесты
- RSS/Atom-адреса P1/P2-источников — машинный реестр `feeds.yaml` рядом (пре-сбор «fetch_feeds» (внутренняя автопроверка репозитория, в чате недоступна — проверь этот пункт вручную)); новый источник в каталог → строка и туда

---

# Англоязычные источники

## Рассылки / Newsletters

| Название | URL | Частота | Подписчики | Фокус | Теги | P |
|---|---|---|---|---|---|---|
| The Rundown AI | https://www.therundown.ai/ | Ежедневно | 2M+ | AI-новости + практика | `ai` | P1 |
| Superhuman AI | https://www.superhuman.ai/ | Ежедневно | 1M+ | Промпты, инструменты, туториалы | `ai`, `ai-tools` | P1 |
| There's An AI for That | https://theresanaiforthat.com/ | Ежедневно | 2.5M | AI-инструменты, open source | `ai`, `ai-tools` | P1 |
| The Neuron | https://www.theneurondaily.com/ | Ежедневно | 500K+ | AI-новости, стиль Morning Brew | `ai` | P1 |
| The Batch (Andrew Ng) | https://www.deeplearning.ai/the-batch/ | Еженедельно | — | Авторитетный обзор AI-исследований | `ai` | P1 |
| Import AI (Jack Clark) | https://importai.substack.com/ | Еженедельно | — | Исследования, политика AI | `ai` | P1 |
| TLDR AI | https://tldr.tech/ai | Ежедневно | 1.25M+ | 5-минутная AI-сводка | `ai` | P1 |
| Ben's Bites | https://bensbites.beehiiv.com/ | Еженедельно | 100K+ | AI с ракурса основателя/инвестора | `ai`, `ai-tools` | P2 |
| AI Fire | https://aifire.co/ | Ежедневно | 65K+ | Практичные AI-гайды | `ai`, `ai-tools` | P1 |
| Mindstream | https://mindstream.news/ | Ежедневно | 150K+ | AI-новости, лёгкий формат | `ai` | P2 |
| Last Week in AI | https://lastweekin.ai/ | Еженедельно | — | Текст + аудио AI-сводки | `ai` | P2 |
| DataNorth AI | https://datanorth.ai/ | Еженедельно | — | Бизнес-кейсы внедрения AI | `ai` | P2 |
| Epoch AI | https://epoch.ai/ | Нерегулярно | — | Прогресс AI, бенчмарки, вычисления | `ai` | P2 |
| AI Safety Newsletter | https://newsletter.safe.ai/ | Еженедельно | — | Безопасность AI, alignment | `ai` | P3 |
| Turing Post | https://www.turingpost.com/ | Еженедельно | 110K+ | AI-исследования, агенты, AI-системы | `ai`, `ai-tools` | P1 |
| Interconnects AI | https://www.interconnects.ai/ | Еженедельно | — | Nathan Lambert — frontier labs, агенты, модели | `ai`, `ai-tools` | P1 |
| Agentplex AI Agents | https://agentplex.substack.com/ | Еженедельно | — | AI-агенты, RAG, CrewAI, LangGraph, agentic workflows | `ai-tools` | P1 |
| Prompt Engineering Daily | https://www.promptengineering.org/ | Ежедневно | — | Практичные промпты, инструменты, ML-обновления | `ai-tools` | P1 |
| The Prompt Index | https://www.thepromptindex.com/newsletter.html | Еженедельно | — | Промпт-инжиниринг, AI-инструменты | `ai-tools` | P2 |
| Excellent Prompts | https://excellentprompts.substack.com/ | Еженедельно | — | Agent Stack, MCP, промпты, практика | `ai-tools` | P2 |
| KubeWeekly | https://www.cncf.io/kubeweekly/ | Еженедельно | — | Официальная рассылка CNCF | `k8s` | P1 |
| LWKD (Last Week in K8s Dev) | https://lwkd.info/ | Еженедельно | — | Code activity в K8s: merge, PR, deprecation | `k8s` | P1 |
| Platform Weekly | https://platformweekly.com/ | Еженедельно | 100K+ | Platform engineering, IDP, DevEx, FinOps | `k8s`, `devops` | P1 |
| TLDR DevOps | https://tldr.tech/devops | Ежедневно | — | DevOps/cloud-native за 5 минут | `k8s`, `devops` | P1 |
| DevOps Weekly | https://www.devopsweekly.com/ | Еженедельно | — | Старейшая DevOps-рассылка (Gareth Rushgrove) | `devops`, `k8s` | P2 |
| SRE Weekly | https://sreweekly.com/ | Еженедельно | — | Reliability: инциденты, постмортемы, инфра | `devops`, `k8s` | P2 |
| Last Week in AWS | https://www.lastweekinaws.com/ | Еженедельно | — | AWS-новости, EKS, Fargate (Corey Quinn) | `cloud`, `k8s` | P3 |
| DevOpsLinks (Faun.dev) | https://faun.dev/ | Еженедельно | — | Community-curated DevOps/SRE/cloud-native ресурсы | `devops`, `k8s` | P3 |
| Bret Fisher Newsletter | https://www.bretfisher.com/newsletter/ | Еженедельно | 4K+ | Cloud-native, контейнеры, K8s-практики | `k8s`, `devops` | P3 |
| The Sequence | https://thesequence.substack.com/ | Несколько раз в неделю | — | Разборы моделей и research с прикладной оптикой | `ai` | P2 |
| AlphaSignal | https://alphasignal.ai/ | Ежедневно | — | Топ-репозитории, статьи и релизы недели для инженеров | `ai`, `ai-tools` | P2 |
| Understanding AI (Timothy B. Lee) | https://www.understandingai.org/ | Еженедельно | — | Объясняющие разборы AI без хайпа: экономика, регуляторика, инженерия | `ai` | P2 |
| Don't Worry About the Vase (Zvi) | https://thezvi.substack.com/ | Еженедельно | — | Самые полные недельные сводки AI-новостей и дискуссий | `ai` | P3 |
| Exponential View | https://www.exponentialview.co/ | Еженедельно | — | Макроэффекты AI и технологий, стратегическая оптика | `ai` | P3 |
| The Gradient | https://thegradient.pub/ | Нерегулярно | — | Эссе и обзоры исследований от практиков ML | `ai` | P3 |
| Stratechery (Ben Thompson) | https://stratechery.com/ | Еженедельно | — | Стратегия платформ и бизнес-модели AI-компаний | `ai`, `general` | P3 |

## Substack / Экспертные блоги

| Название | URL | Автор | Фокус | Теги | P |
|---|---|---|---|---|---|
| One Useful Thing | https://www.oneusefulthing.org/ | Ethan Mollick (Wharton) | Практические тесты AI | `ai` | P1 |
| Latent Space | https://www.latent.space/ | swyx + Alessio | AI-инжиниринг: агенты, модели, инфра | `ai`, `ai-tools` | P1 |
| SemiAnalysis | https://semianalysis.com/ | Dylan Patel | GPU, AI-инфраструктура, дата-центры | `ai`, `cloud` | P1 |
| Ahead of AI | https://magazine.sebastianraschka.com/ | Sebastian Raschka | NLP, ML-исследования | `ai` | P1 |
| Simon Willison's Weblog | https://simonwillison.net/ | Simon Willison | LLM-эксперименты, AI-инструменты | `ai`, `ai-tools` | P1 |
| Chain of Thought | https://every.to/chain-of-thought | Dan Shipper (Every) | AI, инструменты мышления | `ai` | P2 |
| Deep (Dive) Learning | https://cameronrwolfe.substack.com/ | Cameron R. Wolfe | Разборы AI-исследований | `ai` | P2 |
| Hyperdimensional | https://www.hyperdimensional.co/ | Dean W. Ball | AI-политика, регулирование | `ai` | P3 |
| AI Supremacy | https://www.ai-supremacy.com/ | Michael Spencer | Индустриальная AI-аналитика | `ai` | P3 |
| AI Snake Oil | https://www.aisnakeoil.com/ | Arvind Narayanan, Sayash Kapoor | Критический разбор заявлений и бенчмарков AI | `ai` | P3 |
| Eugene Yan | https://eugeneyan.com/ | Eugene Yan | ML-системы и LLM в продакшне, evals, RAG | `ai`, `ai-tools` | P2 |
| Hamel Husain | https://hamel.dev/ | Hamel Husain | Evals, fine-tuning, инженерия LLM-приложений | `ai`, `ai-tools` | P3 |

## Крупные технологические СМИ

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| TechCrunch | https://techcrunch.com/ | Стартапы, раунды, продукты. 17M+ чит./мес. | `general`, `ai`, `cloud` | P2 |
| The Verge | https://www.theverge.com/ | Потребительские технологии, культурное влияние | `general`, `ai` | P2 |
| VentureBeat | https://venturebeat.com/ | Enterprise AI, бизнес-применения | `general`, `ai` | P2 |
| Wired | https://www.wired.com/ | Глубокая аналитика, технологии и общество | `general`, `ai` | P2 |
| Ars Technica | https://arstechnica.com/ | Технически глубокие разборы | `general`, `ai`, `k8s` | P2 |
| MIT Technology Review | https://www.technologyreview.com/ | Авторитетный источник, 120 лет | `general`, `ai` | P2 |
| IEEE Spectrum | https://spectrum.ieee.org/ | Инженерный и исследовательский ракурс | `general`, `ai` | P3 |
| The Information | https://www.theinformation.com/ | Платная подписка, эксклюзивы | `general`, `ai`, `cloud` | P3 |
| The New Stack | https://thenewstack.io/ | Cloud-native, K8s, DevOps, платформенная инженерия | `k8s`, `devops`, `cloud` | P1 |
| InfoQ | https://www.infoq.com/ | Архитектура ПО, K8s, микросервисы | `k8s`, `devops`, `general` | P2 |
| Cloud Native Now | https://cloudnativenow.com/ | Cloud-native новости, K8s, CNCF-экосистема | `k8s`, `cloud` | P2 |
| Container Journal | https://containerjournal.com/ | Контейнеры, K8s, DevOps, микросервисы | `k8s`, `devops` | P2 |
| DevOps.com | https://devops.com/ | DevOps, K8s, CI/CD, SRE-практики | `devops`, `k8s` | P2 |
| Platform Engineering (platformengineering.org) | https://platformengineering.org/ | IDP, платформенная инженерия, DevEx | `k8s`, `devops` | P2 |
| The Register | https://www.theregister.com/ | Облака, инфраструктура, Kubernetes, инциденты вендоров — с цифрами | `k8s`, `cloud`, `general`, `security` | P2 |
| SD Times | https://sdtimes.com/ | Недельные сводки AI-инструментов для разработки, релизы SDK | `ai-tools`, `devops` | P2 |
| The Decoder | https://the-decoder.com/ | AI-новости и релизы моделей, быстрый охват | `ai` | P2 |
| Reuters Technology | https://www.reuters.com/technology/ | Сделки, раунды, регуляторика — первоисточник деловых AI-новостей | `ai`, `general` | P2 |
| InfoWorld | https://www.infoworld.com/ | Облака, языки, AI для разработчиков | `cloud`, `devops`, `ai` | P3 |
| SiliconANGLE | https://siliconangle.com/ | Enterprise-инфраструктура, KubeCon-репортажи | `k8s`, `cloud` | P3 |
| DevClass | https://devclass.com/ | DevOps-инструменты, релизы, CNCF-новости | `devops`, `k8s` | P2 |

## AI-специализированные издания

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| AI News | https://www.artificialintelligence-news.com/ | Enterprise AI, стратегия | `ai` | P2 |
| KDnuggets | https://www.kdnuggets.com/ | AI/ML/Data Science. 500K+ уник./мес. | `ai` | P2 |
| AI Tool Report | https://www.theaireport.ai/ | Обзоры AI-инструментов | `ai`, `ai-tools` | P1 |
| Towards Data Science | https://towardsdatascience.com/ | Статьи от практиков ML/DS | `ai` | P3 |
| Analytics Insight | https://www.analyticsinsight.net/ | Big data, AI-компании | `ai` | P3 |

## Исследовательские и вендорские блоги

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| OpenAI Blog | https://openai.com/blog | Модели, исследования, безопасность | `ai` | P1 |
| Google Research | https://blog.research.google/ | ML, NLP, computer vision | `ai` | P1 |
| DeepMind Blog | https://deepmind.google/discover/blog/ | Алгоритмы, научные применения AI | `ai` | P1 |
| Anthropic Research | https://www.anthropic.com/research | Безопасность AI, интерпретируемость | `ai` | P1 |
| Meta AI Blog | https://ai.meta.com/blog/ | LLaMA, open-source модели | `ai` | P1 |
| Hugging Face Blog | https://huggingface.co/blog | Open-source ML, NLP, туториалы | `ai`, `ai-tools` | P1 |
| Microsoft Research | https://www.microsoft.com/en-us/research/blog/ | AI, Azure AI | `ai`, `cloud` | P2 |
| NVIDIA AI Blog | https://blogs.nvidia.com/blog/category/deep-learning/ | GPU, inference, AI-инфра | `ai` | P2 |
| Apple ML Blog | https://machinelearning.apple.com/ | On-device ML, приватность | `ai` | P3 |
| BAIR Blog (UC Berkeley) | https://bair.berkeley.edu/blog/ | Академические AI-исследования | `ai` | P3 |
| Kubernetes Blog | https://kubernetes.io/blog/ | Официальный блог K8s: релизы, KEP, security | `k8s` | P1 |
| CNCF Blog | https://www.cncf.io/blog/ | Экосистема CNCF, проекты, кейсы | `k8s`, `cloud` | P1 |
| CNCF Contributors Blog | https://contribute.cncf.io/blog/ | Cloud Native Project Monthly (CNPM), обзоры изменений | `k8s` | P2 |
| Isovalent Blog (Cilium/eBPF) | https://isovalent.com/blog/ | eBPF, Cilium, сетевая безопасность в K8s | `k8s`, `security` | P1 |
| Linkerd Blog | https://linkerd.io/blog/ | Service mesh, mTLS, observability | `k8s` | P2 |
| Argo Blog | https://blog.argoproj.io/ | GitOps, CD, workflows в K8s | `k8s`, `devops` | P2 |
| Istio Blog | https://istio.io/latest/blog/ | Service mesh, traffic management | `k8s` | P2 |
| Crossplane Blog | https://blog.crossplane.io/ | Infrastructure as Code, control planes | `k8s`, `cloud` | P3 |
| Google GKE Blog | https://cloud.google.com/blog/products/containers-kubernetes | GKE, Autopilot, K8s на GCP | `k8s`, `cloud` | P1 |
| AWS Containers Blog | https://aws.amazon.com/blogs/containers/ | EKS, Fargate, контейнеры на AWS | `k8s`, `cloud` | P1 |
| Azure Kubernetes Blog | https://learn.microsoft.com/en-us/azure/aks/ | AKS, Azure Arc, контейнеры на Azure | `k8s`, `cloud` | P2 |
| Red Hat OpenShift Blog | https://www.redhat.com/en/blog/channel/red-hat-openshift | OpenShift, enterprise K8s | `k8s` | P2 |
| Buoyant Blog (Linkerd) | https://buoyant.io/blog | Service mesh, Linkerd, mTLS | `k8s` | P2 |
| Sysdig Blog | https://sysdig.com/blog/ | K8s security, runtime protection, Falco | `k8s`, `security` | P2 |
| Aqua Security Blog | https://blog.aquasec.com/ | Container security, K8s compliance, Trivy | `k8s`, `security` | P2 |
| Tigera Blog (Calico) | https://www.tigera.io/blog/ | Network policy, Calico, eBPF | `k8s`, `security` | P2 |
| Fairwinds Blog | https://www.fairwinds.com/blog | K8s governance, Polaris, Goldilocks | `k8s`, `devops` | P3 |
| Palark Blog | https://blog.palark.com/ | K8s best practices, werf, инфра | `k8s`, `devops` | P3 |
| Loft Labs Blog (vCluster) | https://loft.sh/blog | Virtual clusters, multi-tenancy, DevEx | `k8s` | P3 |
| Fluxcd Blog | https://fluxcd.io/blog/ | GitOps, CD, source controller | `k8s`, `devops` | P3 |
| Learnk8s | https://learnk8s.io/blog | K8s best practices, архитектурные паттерны | `k8s` | P3 |
| Spacelift Blog | https://spacelift.io/blog | IaC, K8s, инфраструктурная автоматизация | `k8s`, `devops`, `cloud` | P3 |
| Spotify Engineering | https://engineering.atspotify.com/ | Production K8s, service mesh, observability в масштабе (часто переводят на Хабр) | `k8s`, `devops` | P2 |
| Datadog Security Labs | https://securitylabs.datadoghq.com/ | K8s/контейнерная безопасность, runtime detection (часто переводят на Хабр) | `k8s`, `security` | P2 |
| Container Solutions Blog | https://blog.container-solutions.com/ | Cloud-native consulting: миграции, K8s-патерны, GitOps | `k8s`, `devops` | P3 |
| Pluralsight Tech Blog | https://www.pluralsight.com/resources/blog/cloud | K8s tutorials, инфраструктурные практики | `k8s`, `cloud` | P3 |
| Cloudflare Blog | https://blog.cloudflare.com/ | Edge K8s, Workers, container engineering (источник часто переводят) | `k8s`, `cloud`, `security` | P2 |
| Netflix Tech Blog | https://netflixtechblog.com/ | Production-инженерия, observability, chaos engineering | `k8s`, `devops` | P2 |
| Uber Engineering | https://www.uber.com/blog/engineering/ | Микросервисы, production K8s, data platform | `k8s`, `data`, `devops` | P2 |
| Meta Engineering | https://engineering.fb.com/ | Архитектура в масштабе, observability, infra | `k8s`, `devops` | P3 |
| ITNEXT (Medium) | https://itnext.io/ | Платформа лонгридов: K8s deep dives, CNI, операторы (Flant часто переводит) | `k8s`, `devops` | P1 |
| Better Programming (Medium) | https://betterprogramming.pub/ | Платформа: K8s, инфра, архитектурные разборы | `k8s`, `devops` | P3 |
| DevOps.dev (Medium) | https://blog.devops.dev/ | Платформа: K8s, CI/CD, инфраструктурные гайды и deep dive от практиков | `k8s`, `devops` | P3 |
| Kubernetes Contributor Blog | https://www.kubernetes.dev/blog/ | Contributor-side: SIG/WG, дискуссии вокруг проекта, архитектурные изменения | `k8s` | P2 |
| Red Hat Blog | https://www.redhat.com/en/blog | OpenShift/K8s engineering, enterprise cloud-native | `k8s` | P2 |
| Solo.io Blog | https://www.solo.io/blog/ | Gateway API, service mesh, AI-on-Kubernetes | `k8s` | P2 |
| Komodor Blog | https://komodor.com/blog/category/kubernetes/ | Troubleshooting, platform engineering, SRE-практика | `k8s`, `devops` | P2 |
| KodeKloud Blog | https://kodekloud.com/blog/ | Учебные разборы: базовые темы, экзамены CKA/CKAD, lab-driven практика | `k8s`, `devops` | P3 |
| werf Blog | https://blog.werf.io/ | CI/CD, GitOps, доставка приложений в K8s | `k8s`, `devops` | P3 |
| VMware Tanzu Blog | https://blogs.vmware.com/tanzu/kubernetes/ | K8s, service mesh, Harbor, Argo CD, enterprise app platform | `k8s` | P3 |
| Mirantis Blog | https://www.mirantis.com/blog/ | MKE, lifecycle management, Ceph-on-K8s, enterprise networking | `k8s` | P3 |
| Portworx Blog | https://portworx.com/blog/ | Storage, data services, backup и DR на Kubernetes | `k8s` | P3 |
| Giant Swarm Blog | https://www.giantswarm.io/blog | Platform engineering, K8s-практики, вебинары | `k8s`, `devops` | P3 |
| Spectro Cloud Blog | https://www.spectrocloud.com/blog | Edge, bare-metal, multi-cluster, production K8s | `k8s` | P3 |
| Akuity Blog | https://akuity.io/blog | GitOps, Argo CD, application delivery | `k8s`, `devops` | P3 |
| Rafay Blog | https://docs.rafay.co/blog/category/kubernetes/ | Multi-cluster management, lifecycle updates | `k8s` | P3 |
| Platform9 Blog | https://platform9.com/blog/ | Hybrid/private cloud, platform operations | `k8s` | P3 |
| Devtron Blog | https://devtron.ai/blog/tag/kubernetes/ | Platform engineering, dashboarding, операции K8s | `k8s`, `devops` | P3 |
| Data on Kubernetes (DoK) | https://dok.community/ | Stateful/data workloads на K8s, митапы, видео-архив | `k8s`, `data` | P3 |
| Anthropic News | https://www.anthropic.com/news | Релизы моделей и продуктов Anthropic (анонсы — здесь, research — отдельно) | `ai`, `ai-tools` | P1 |
| Anthropic Engineering | https://www.anthropic.com/engineering | Инженерные разборы: агенты, Claude Code, MCP, контекст-инжиниринг | `ai-tools`, `ai` | P1 |
| Google AI Blog | https://blog.google/technology/ai/ | Продуктовые анонсы Gemini и AI-фич Google (research — Google Research) | `ai`, `ai-tools` | P1 |
| Google Developers Blog | https://developers.googleblog.com/ | Gemini API, SDK, инструменты для разработчиков | `ai-tools` | P2 |
| Mistral AI News | https://mistral.ai/news | Релизы моделей Mistral, open weights | `ai` | P2 |
| Qwen Blog | https://qwenlm.github.io/blog/ | Релизы Qwen (Alibaba), open weights, бенчмарки | `ai` | P2 |
| xAI News | https://x.ai/news | Релизы Grok | `ai` | P3 |
| Cohere Blog | https://cohere.com/blog | Enterprise LLM, RAG, embeddings | `ai` | P3 |
| Microsoft AI Blog | https://blogs.microsoft.com/ai/ | Copilot, Azure AI, продуктовые анонсы | `ai`, `ai-tools`, `cloud` | P2 |
| AWS Machine Learning Blog | https://aws.amazon.com/blogs/machine-learning/ | Bedrock, SageMaker, инференс на AWS | `ai`, `cloud` | P2 |
| NVIDIA Technical Blog | https://developer.nvidia.com/blog/ | Инференс, GPU на Kubernetes, DRA, NIM — источник кандидатов на перевод | `ai`, `k8s` | P1 |
| Model Context Protocol Blog | https://blog.modelcontextprotocol.io/ | Спецификация MCP, релизы и roadmap протокола | `ai-tools` | P1 |
| Cursor Blog | https://cursor.com/blog | Релизы Cursor, Composer, агентные фичи редактора | `ai-tools` | P1 |
| GitHub Blog | https://github.blog/ | Copilot, Actions, changelog платформы | `ai-tools`, `devops` | P1 |
| GitHub Changelog | https://github.blog/changelog/ | Ежедневный changelog GitHub и Copilot | `ai-tools`, `devops` | P2 |
| LangChain Blog | https://blog.langchain.com/ | LangChain, LangGraph, LangSmith — агентные фреймворки | `ai-tools` | P1 |
| LlamaIndex Blog | https://www.llamaindex.ai/blog | RAG, агенты над документами | `ai-tools` | P2 |
| vLLM Blog | https://blog.vllm.ai/ | Инференс-движок vLLM: релизы, производительность, Kubernetes | `ai`, `k8s` | P2 |
| Ollama Blog | https://ollama.com/blog | Локальный запуск моделей, новые модели в каталоге | `ai-tools` | P2 |
| JetBrains AI Blog | https://blog.jetbrains.com/ai/ | AI Assistant, Junie, агенты в IDE | `ai-tools` | P2 |
| OpenAI Developers (changelog) | https://platform.openai.com/docs/changelog | Изменения API, моделей и SDK OpenAI | `ai-tools` | P2 |
| Cilium Blog | https://cilium.io/blog/ | Релизы Cilium, eBPF, Tetragon, Hubble | `k8s`, `security` | P1 |
| CAST AI Blog | https://cast.ai/blog/ | Оптимизация Kubernetes, GPU, DRA, отчёты по утилизации | `k8s`, `cloud` | P2 |
| Backstage Blog | https://backstage.io/blog/ | IDP, платформенная инженерия, релизы Backstage | `k8s`, `devops` | P2 |
| OpenTelemetry Blog | https://opentelemetry.io/blog/ | Релизы OTel, семантические конвенции, коллектор | `devops`, `k8s` | P2 |
| Grafana Labs Blog | https://grafana.com/blog/ | Наблюдаемость, Loki/Tempo/Mimir, Kubernetes-мониторинг | `devops`, `k8s` | P2 |
| HashiCorp Blog | https://www.hashicorp.com/blog | Terraform, Vault, Consul — релизы и практики | `devops`, `cloud` | P2 |
| Docker Blog | https://www.docker.com/blog/ | Docker Desktop, образы, безопасность цепочки поставки | `devops`, `k8s` | P2 |
| Chainguard Unchained | https://www.chainguard.dev/unchained | Supply chain security, минимальные образы, CVE-политика | `security`, `k8s` | P2 |
| Wiz Blog | https://www.wiz.io/blog | Cloud security research, уязвимости в managed-платформах | `security`, `cloud`, `k8s` | P2 |
| Kyverno Blog | https://kyverno.io/blog/ | Policy-as-code для Kubernetes | `k8s`, `security` | P3 |
| Kubeflow Blog | https://blog.kubeflow.org/ | ML на Kubernetes: Kubeflow, KServe, Trainer | `k8s`, `ai` | P3 |
| AWS News Blog | https://aws.amazon.com/blogs/aws/ | Анонсы сервисов AWS | `cloud` | P2 |
| Microsoft Azure Blog | https://azure.microsoft.com/en-us/blog/ | Анонсы сервисов Azure | `cloud` | P3 |
| OpenInfra Superuser | https://superuser.openinfra.org/ | OpenStack и OpenInfra: релизы, кейсы операторов — база VK Cloud | `cloud`, `k8s` | P2 |
| Red Hat Developer | https://developers.redhat.com/blog | OpenShift, контейнеры, разработка под Kubernetes | `k8s`, `devops` | P3 |

## Агрегаторы и справочники

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| arXiv (cs.AI) | https://arxiv.org/list/cs.AI/recent | Первоисточник AI-статей | `ai` | P2 |
| alphaXiv | https://www.alphaxiv.org/ | arXiv с обсуждениями | `ai` | P2 |
| Hugging Face Papers | https://huggingface.co/papers | Trending AI-статьи | `ai` | P2 |
| Semantic Scholar | https://www.semanticscholar.org/ | AI-поиск по научным статьям | `ai` | P3 |
| Learn Prompting | https://learnprompting.org/ | Образовательный ресурс по промпт-инжинирингу | `ai-tools` | P2 |
| DAIR.AI Prompt Engineering Guide | https://github.com/dair-ai/Prompt-Engineering-Guide | Гайды, статьи, ноутбуки по промпт-инжинирингу, RAG, агентам | `ai-tools` | P1 |
| Awesome ChatGPT Prompts | https://github.com/f/awesome-chatgpt-prompts | 143K+ звёзд, крупнейшая open-source библиотека промптов | `ai-tools` | P1 |
| Awesome Claude Prompts | https://github.com/langgptai/awesome-claude-prompts | 70+ категорий промптов для Claude, XML-структура | `ai-tools` | P1 |
| Awesome Prompt Engineering | https://github.com/promptslab/Awesome-Prompt-Engineering | Курируемые ресурсы по промпт-инжинирингу, MCP, гайды | `ai-tools` | P2 |
| Awesome AI System Prompts | https://github.com/dontriskit/awesome-ai-system-prompts | Системные промпты v0, Manus, ChatGPT, Claude Code, Cursor | `ai-tools` | P2 |
| Awesome Claude Code | https://github.com/hesreallyhim/awesome-claude-code | Навыки, хуки, слеш-команды, оркестраторы для Claude Code | `ai-tools` | P2 |
| LangCopilot Prompt Library | https://langcopilot.com/tools/prompt-library | 20+ production-ready промптов для GPT, Claude, Gemini | `ai-tools` | P2 |
| Prompting Guide | https://www.promptingguide.ai/ | Открытый справочник техник промптинга (zero-shot, CoT, ReAct), есть RU-раздел | `ai-tools` | P1 |
| System Prompts Collection | https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools | Полные системные промпты 30+ инструментов: Cursor, Devin, Lovable, Claude Code | `ai-tools` | P2 |
| OpenAI Academy Prompt Packs | https://academy.openai.com/ | Официальные пакеты промптов от OpenAI: архитектура, дебаг, анализ | `ai-tools` | P2 |
| God of Prompt | https://www.godofprompt.ai/prompt-library | 30 000+ промптов для ChatGPT, Claude, Gemini, Midjourney | `ai-tools` | P2 |
| AIPRM | https://www.aiprm.com/ | Браузерное расширение с библиотекой промптов, встроенное в ChatGPT | `ai-tools` | P3 |
| Generative Programmer | https://generativeprogrammer.com/ | Живой список лучших ресурсов по промпт-инжинирингу | `ai-tools` | P3 |
| FlowGPT | https://flowgpt.com/ | Коллекции промптов с объяснениями и рейтингами | `ai-tools` | P3 |
| PromptBase | https://promptbase.com/ | Маркетплейс промптов, тестированные шаблоны | `ai-tools` | P3 |
| CNCF Landscape | https://landscape.cncf.io/ | Карта проектов CNCF-экосистемы | `k8s`, `cloud` | P3 |
| CNCF Radar | https://radar.cncf.io/ | Рекомендации CNCF по технологиям | `k8s` | P3 |
| Hacker News | https://news.ycombinator.com/ | Фронт-страница как индикатор резонанса материала (не первоисточник) | `general`, `ai`, `k8s` | P2 |
| LMArena Leaderboard | https://lmarena.ai/ | Рейтинг моделей по слепым сравнениям — цитируемая метрика релизов | `ai` | P2 |
| Artificial Analysis | https://artificialanalysis.ai/ | Независимые бенчмарки скорости, цены и качества моделей и провайдеров | `ai` | P2 |
| SWE-bench Leaderboard | https://www.swebench.com/ | Официальные результаты SWE-bench (кодинг-агенты) | `ai`, `ai-tools` | P2 |
| Kubernetes Releases (GitHub) | https://github.com/kubernetes/kubernetes/releases | Первоисточник релизов и патчей Kubernetes (Atom-фид) | `k8s` | P1 |
| Kubernetes CVE Feed | https://kubernetes.io/docs/reference/issues-security/official-cve-feed/ | Официальный фид CVE Kubernetes | `k8s`, `security` | P1 |
| Stanford AI Index | https://aiindex.stanford.edu/ | Годовой отчёт с цифрами по индустрии AI | `ai` | P3 |
| State of AI Report | https://www.stateof.ai/ | Годовой обзор Air Street Capital | `ai` | P3 |

## Блоги экспертов

| Название | URL | Автор | Фокус | Теги | P |
|---|---|---|---|---|---|
| Cameron R. Wolfe | https://cameronrwolfe.substack.com/ | Cameron Wolfe | Техники промптинга: Progressive-Hint, CoT, галлюцинации | `ai`, `ai-tools` | P2 |
| Lilian Weng's Blog | https://lilianweng.github.io/ | Research lead OpenAI | Transformers, agents, RLHF | `ai` | P3 |
| Jay Alammar's Blog | https://jalammar.github.io/ | Jay Alammar | Визуальные объяснения моделей | `ai` | P3 |
| Chip Huyen's Blog | https://huyenchip.com/blog/ | Chip Huyen | MLOps, ML-системы в продакшне | `ai`, `devops` | P3 |
| Andrej Karpathy | https://www.youtube.com/@AndrejKarpathy | Ex-Tesla/OpenAI | Образовательный контент по нейросетям | `ai` | P3 |
| Kelsey Hightower | https://github.com/kelseyhightower | Google, K8s advocate | K8s best practices, конфигурации | `k8s` | P3 |
| Liz Rice | https://lizrice.com/ | Chief OSS Officer, Isovalent | eBPF, K8s security, containers | `k8s`, `security` | P3 |
| Ivan Velichko | https://iximiuz.com/ | Ivan Velichko | Контейнеры, K8s internals, networking | `k8s`, `devops` | P2 |
| Ahmet Alp Balkan | https://ahmet.im/blog/ | Ahmet Alp Balkan | K8s controllers, kubectl, Google Cloud (часто переводят на Хабр) | `k8s` | P2 |
| Daniel Mangum | https://danielmangum.com/posts/ | Daniel Mangum | Crossplane, K8s internals, operators (Upbound) | `k8s` | P3 |
| Dean Lewis (vEducate) | https://veducate.co.uk/ | Dean Lewis | K8s troubleshooting, finalizers, VMware Tanzu (часто переводят на Хабр) | `k8s`, `devops` | P3 |
| Christophe Tafani-Dereeper | https://blog.christophetd.fr/ | Christophe Tafani-Dereeper | K8s security, container escapes, Datadog Security Labs (часто переводят на Хабр) | `k8s`, `security` | P2 |
| Bret Fisher | https://www.bretfisher.com/blog/ | Bret Fisher | Docker, K8s practitioner content, образовательные разборы | `k8s`, `devops` | P3 |
| Andrew Chen (Kubernetes Failure Stories) | https://k8s.af/ | Кураторская подборка | Реальные постмортемы K8s-аварий: ценные кейсы для перевода | `k8s`, `devops` | P3 |
| Lukas Eichler (Glasskube) | https://glasskube.eu/en/blog/ | Lukas Eichler | K8s package management, operators в Go | `k8s` | P3 |
| Jérôme Petazzoni | https://jpetazzo.github.io/ | Jérôme Petazzoni | Docker/K8s internals, DNS, сети; создатель Container Training (активен, англ./фр.) | `k8s`, `devops` | P2 |
| Natan Yellin (Robusta) | https://home.robusta.dev/blog | Natan Yellin | K8s troubleshooting, OOMKilled, memory/CPU limits — формат «что нужно знать», материал под перевод | `k8s`, `devops` | P2 |
| Justin Garrison | https://justingarrison.com/blog/ | Justin Garrison | K8s в продакшне, cloud-native, ретроспективы (ex-AWS, ex-Disney) | `k8s`, `devops` | P3 |
| Mat Duggan | https://matduggan.com/ | Mat Duggan | Критические разборы K8s/DevOps и инфра-практик (вирусные лонгриды) | `k8s`, `devops` | P3 |
| Rory McCune (raesene) | https://www.mccune.org.uk/articles/ | Rory McCune | K8s/контейнерная безопасность, security fundamentals (Datadog, Aqua, NCC) | `k8s`, `security` | P3 |
| David Flanagan (Rawkode Academy) | https://rawkode.academy/ | David Flanagan | Cloud-native, K8s, Klustered — разборы поломок кластеров (преим. видео + статьи) | `k8s`, `devops` | P3 |
| Hristo Stoychev (Medium) | https://medium.com/@h.stoychev87 | Hristo Stoychev | Серия K8s deep dive: storage, networking, архитектура | `k8s` | P3 |
| Arthur Chiao | https://arthurchiao.art/articles/ | Arthur Chiao | Глубокие разборы kube-proxy, RBAC, network policy, Cilium, packet path | `k8s`, `devops` | P2 |

## YouTube-каналы (AI-инструменты и агенты)

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| Matt Wolfe | https://www.youtube.com/@MattVidPro | Первым освещает релизы моделей и AI-инструменты | `ai-tools` | P2 |
| AllAboutAI (Ondrej) | https://www.youtube.com/@AllAboutAI | Туториалы по Claude, AI-агенты, практика | `ai-tools` | P2 |
| The AI Advantage | https://www.youtube.com/@TheAiAdvantage | Промпт-инжиниринг, автоматизация, AI-воркфлоу | `ai-tools` | P2 |
| The AI Grid | https://www.youtube.com/@TheAiGrid | Демо новейших AI-инструментов и моделей | `ai-tools` | P3 |
| AI Foundations | https://www.youtube.com/@AIFoundationsOfficial | Vibe coding, AI-агенты, автоматизация | `ai-tools` | P3 |

## Подкасты и видео

| Название | URL | Частота | Фокус | Теги | P |
|---|---|---|---|---|---|
| Lex Fridman Podcast | https://lexfridman.com/podcast/ | Еженедельно | Интервью с лидерами AI | `ai` | P3 |
| Dwarkesh Patel Podcast | https://www.dwarkeshpatel.com/ | Нерегулярно | Глубокие разговоры с ключевыми фигурами AI | `ai` | P3 |
| Hard Fork (NYT) | https://www.nytimes.com/column/hard-fork | Еженедельно | Tech/AI подкаст NYT | `ai`, `general` | P3 |
| TWIML AI Podcast | https://twimlai.com/ | Еженедельно | Интервью с ML-исследователями | `ai` | P3 |
| NVIDIA AI Podcast | https://blogs.nvidia.com/ai-podcast/ | Раз в 2 нед. | Интервью с AI-практиками | `ai` | P3 |
| Kubernetes Podcast | https://kubernetespodcast.com/ | Еженедельно | Официальный подкаст от Google (K8s-новости) | `k8s` | P1 |
| Cloud Native Podcast | — | Нерегулярно | CNCF-экосистема, cloud-native практики | `k8s`, `cloud` | P3 |
| Kubernetes Bytes | https://www.intothekube.com/ | Раз в 2 нед. | K8s deep dives, tools, best practices | `k8s` | P3 |
| Ship It! (Changelog) | https://changelog.com/shipit | Еженедельно | Production infra, K8s, DevOps | `k8s`, `devops` | P3 |
| DevOps Дефлопе | https://www.youtube.com/@devopsdeflope | Еженедельно | DevOps/K8s-подкаст (RU), интервью с инженерами | `k8s`, `devops` | P2 |
| The DevOps Kitchen Talks | — | Нерегулярно | DevOps-практики, K8s в продакшне (RU) | `k8s`, `devops` | P3 |
| Cloud Native Compass | — | Еженедельно | K8s, cloud-native тренды, интервью с мейнтейнерами CNCF | `k8s`, `cloud` | P3 |
| The Cron Job | — | Нерегулярно | K8s quirks, cost optimization, scaling, reliability | `k8s` | P3 |
| Software Defined Talk | https://www.softwaredefinedtalk.com/ | Еженедельно | Обзоры новостей AWS, Azure, GCP, CNCF | `cloud`, `k8s` | P3 |
| DevZen Podcast | — | Еженедельно | Технический подкаст (RU): программирование, DevOps | `devops`, `k8s` | P3 |
| KubeFM | https://kube.fm/ | Регулярно | Community-подкаст: практики, operators, GitOps/platform engineering | `k8s`, `devops` | P3 |

---

# Русскоязычные источники

## Деловые и технологические СМИ

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| Forbes Russia (Технологии) | https://www.forbes.ru/tekhnologii | Аналитика AI-рынка, инвестиции | `ai`, `general` | P1 |
| РБК Тренды | https://trends.rbc.ru/ | Технологические тренды, регулирование | `ai`, `general` | P1 |
| Коммерсантъ (тема AI) | https://www.kommersant.ru/theme/2912 | Стратегия AI в России и мире | `ai`, `general` | P2 |
| Ведомости | https://www.vedomosti.ru/ | AI-агенты в бизнесе | `ai`, `general` | P2 |
| TAdviser | https://www.tadviser.ru/ | Госполитика в ИТ, крупные внедрения | `general`, `ai`, `cloud` | P1 |
| CNews | https://www.cnews.ru/ | Enterprise IT, AI, облака | `general`, `ai`, `cloud`, `k8s` | P1 |
| DTF | https://dtf.ru/ | Нейросети, AI-инструменты, генеративный AI | `ai`, `ai-tools` | P2 |
| Хайтек | https://hightech.fm/ | Технологические новости, AI, переводы зарубежных материалов | `ai`, `general` | P2 |
| RB.RU | https://rb.ru/ | Стартапы, AI-рынок, деловая оптика | `ai`, `general` | P3 |
| SecurityLab.ru | https://www.securitylab.ru/ | Уязвимости, инциденты, регуляторика ИБ | `security`, `k8s` | P2 |
| Anti-Malware.ru | https://www.anti-malware.ru/ | Рынок ИБ России, обзоры, аналитика | `security` | P3 |
| OpenNET | https://www.opennet.ru/ | Релизы open source, ядро, контейнеры, CVE — RU-первоисточник по релизам | `k8s`, `devops`, `security`, `general` | P1 |

## Технологические платформы

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| Хабр (хабы AI/ML) | https://habr.com/ru/hubs/artificial_intelligence/ | AI/ML-контент | `ai` | P1 |
| Хабр (хаб Kubernetes) | https://habr.com/ru/hubs/kubernetes/ | K8s-статьи, туториалы, кейсы | `k8s` | P1 |
| Хабр (хаб DevOps) | https://habr.com/ru/hubs/devops/ | DevOps-практики, CI/CD, инфра | `devops`, `k8s` | P1 |
| VC.ru (секция AI) | https://vc.ru/ai | AI-стартапы, инструменты | `ai`, `ai-tools` | P1 |
| Open Data Science (ODS.ai) | https://ods.ai/ | Сообщество DS, 50K+ участников | `ai` | P1 |

## Корпоративные блоги на Хабр

| Название | URL | Фокус | Теги | P |
|---|---|---|---|---|
| Timeweb Cloud | https://habr.com/ru/companies/timeweb/ | Еженедельные «Нейро-дайджесты» | `ai`, `ai-tools` | P2 |
| BotHub | https://habr.com/ru/companies/bothub/ | Аналитика трендов ML | `ai` | P2 |
| Яндекс | https://habr.com/ru/companies/yandex/ | YandexGPT, ML, Yandex Cloud K8s | `ai`, `k8s`, `cloud` | P2 |
| Сбер AI | https://habr.com/ru/companies/sberbank/ | GigaChat, Kandinsky | `ai` | P2 |
| VK | https://habr.com/ru/companies/vk/ | ML в соцсетях, VK Cloud K8s | `ai`, `k8s`, `cloud` | P2 |
| OTUS | https://otus.ru/journal/ | Образование: ML, MLOps, DevOps | `ai`, `devops` | P3 |
| Флант | https://habr.com/ru/companies/flant/ | K8s, DevOps, Deckhouse (K8s-платформа) | `k8s`, `devops` | P1 |
| Selectel | https://habr.com/ru/companies/selectel/ | Облако, K8s, managed-сервисы | `k8s`, `cloud` | P2 |
| VK Cloud | https://habr.com/ru/companies/vk_cloud/ | Managed K8s, облачная инфраструктура | `k8s`, `cloud` | P2 |
| Deckhouse (Флант) | https://deckhouse.ru/blog/ | K8s-платформа Deckhouse, best practices | `k8s` | P1 |
| Southbridge | https://southbridge.io/blog | K8s, DevOps, managed services | `k8s`, `devops` | P2 |
| Yandex Cloud | https://yandex.cloud/ru/blog | Managed K8s, облачная инфра, Yandex Cloud | `k8s`, `cloud` | P2 |
| tproger.ru | https://tproger.ru/ | Разработка, DevOps, K8s-туториалы | `k8s`, `devops`, `general` | P3 |
| Slurm | https://slurm.io/blog | Обучение и эксплуатация K8s/DevOps: logging, kubelet, реальные сценарии | `k8s`, `devops` | P2 |
| VK Tech | https://habr.com/ru/companies/vktech/ | Managed K8s в VK Cloud, stress-testing, архитектурные статьи | `k8s`, `cloud` | P2 |
| Cloud.ru | https://cloud.ru/blog | Гайды и кейсы по Managed K8s, миграции | `k8s`, `cloud` | P3 |
| KTS | https://habr.com/ru/companies/kts/ | Cilium, CNI, K8s-паттерны, переводы | `k8s`, `devops` | P2 |
| МТС Web Services | https://habr.com/ru/companies/mts/ | Облако MWS, Kubernetes, инфраструктура | `k8s`, `cloud` | P2 |
| Ozon Tech | https://habr.com/ru/companies/ozontech/ | Платформа, Kubernetes в масштабе, SRE | `k8s`, `devops` | P2 |
| Авито | https://habr.com/ru/companies/avito/ | Платформенная инженерия, Kubernetes, Flink на K8s | `k8s`, `devops` | P2 |
| Т-Банк | https://habr.com/ru/companies/tbank/ | Инфраструктура, Kubernetes, ML-платформа | `k8s`, `devops`, `ai` | P2 |
| ITSumma | https://habr.com/ru/companies/itsumma/ | Эксплуатация, SRE, Kubernetes | `devops`, `k8s` | P3 |
| Лаборатория Касперского | https://habr.com/ru/companies/kaspersky/ | Исследования угроз, безопасность контейнеров | `security` | P3 |

## Telegram-каналы

| Название | Handle | Фокус | Теги | P |
|---|---|---|---|---|
| Machinelearning | @ai_machinelearning_big_data | AI/ML/DL-новости, релизы | `ai`, `ai-tools` | P1 |
| Data Science by ODS.ai | @ods_ai | DS-сообщество, ресёрч | `ai` | P1 |
| Искусственный интеллект | @vistehno | Наука, технологии, AI-новости | `ai` | P2 |
| ИИ и Высокие Технологии | @artifintel | AI, ML, NLP, VR/AR | `ai` | P2 |
| gonzo-обзоры ML статей | — | AI/ML/DL, авторские обзоры | `ai` | P2 |
| Small Data Science | — | ML, DL, анализ данных | `ai` | P3 |
| Старший Авгур | — | ML-подборки, неочевидные тренды | `ai` | P3 |
| Not Boring Tech | @notboring_tech | Claude Code, AI-агенты, MCP, автоматизация | `ai-tools` | P1 |
| Нейродвиж | @neuraldvig | Релизы нейросетей, промпты, эксперименты | `ai-tools` | P1 |
| эйай ньюз | @ai_newz | AI-новости, аналитика, нейродайджесты | `ai`, `ai-tools` | P1 |
| Точки над ИИ | @TochkiNadAI | Тесты AI-сервисов, навигация по задачам | `ai-tools` | P1 |
| LLM под капотом | @llm_under_hood | Практика LLM, архитектура AI-решений | `ai`, `ai-tools` | P1 |
| Сиолошная | @seeallochnaya | Разборы ML-исследований, бенчмарки моделей | `ai`, `ai-tools` | P2 |
| Нейроканал (Tproger) | @neuro_channel | AI-новости, обзоры, инструменты | `ai-tools` | P2 |
| ChatGPT / Нейросети | @gptpublic | AI-новости, кейсы, обзоры инструментов | `ai-tools` | P2 |
| Hi, AI! | @hiaimedia | AI для продвинутых, интервью, обзоры | `ai-tools` | P2 |
| Castalia | @Castalia_Ai | Дайджесты AI-сервисов, подборки по темам | `ai-tools` | P2 |
| Tips AI | @tips_ai | Лайфхаки AI-сервисов, обновления инструментов | `ai-tools` | P2 |
| ML Product Hub | @ml_product | ML-кейсы, исследования для PM и DS | `ai`, `ai-tools` | P2 |
| Addmeto (Себрант) | @addmeto | AI-новости от экс-директора Яндекса | `ai`, `ai-tools` | P2 |
| TechSparks | @techsparks | Влияние технологий, переводы англоязычных материалов | `ai`, `ai-tools` | P2 |
| Prompt Engineering | @prompt_ai | Промпты для ChatGPT, Gemini, Midjourney, Stable Diffusion | `ai-tools` | P2 |
| Промт дня (Дамир Халилов) | @ai2smm | Ежедневный промпт для бизнеса и маркетинга | `ai-tools` | P2 |
| kybernetixxx | @kybernetixxx | Авторский канал промпт-инженера: практика внедрения AI | `ai-tools` | P2 |
| Ринат Шакиров / Промпты | @dailyprompts | Готовые промпты, новые модели, сервисы | `ai-tools` | P3 |
| iSimplify | @iSimplify | Бесплатные AI-инструменты и расширения | `ai-tools` | P3 |
| Нейросекта | @nsekt | Промпты для дизайнеров, воркшопы | `ai-tools` | P3 |
| Ai molodca | @strangedalle | Тесты генерации видео (Sora, Runway, Pika) | `ai-tools` | P3 |
| DevOps Channel | @devops_channel | DevOps-новости, инструменты | `devops`, `k8s` | P1 |
| Kubernetes / DevOps | @k8s_devops | K8s-новости, релизы, best practices | `k8s` | P1 |
| DevOps Deflope News | @devops_deflope | DevOps-новости, K8s, CI/CD | `k8s`, `devops` | P1 |
| Mops DevOps | @maboroshi_devops | K8s, Terraform, Helm, практики | `k8s`, `devops` | P2 |
| i_DevOps | @i_DevOps | DevOps/K8s-статьи, инструменты | `k8s`, `devops` | P2 |
| Kubernative | @kubernative | K8s internals, операторы, CRD | `k8s` | P2 |
| kubernetes_ru | @kubernetes_ru | Русскоязычное K8s-сообщество | `k8s` | P2 |
| k8s (in)security | @k8s_security | Безопасность K8s, CVE, hardening | `k8s`, `security` | P1 |
| CatOps | @catops | DevOps/SRE-практики, инфраструктура | `devops`, `k8s` | P2 |
| Пятничный деплой | @friday_deploy | DevOps-юмор, инструменты, K8s | `devops`, `k8s` | P3 |
| werf_ru | @werf_ru | werf (CI/CD для K8s), Helm, деплой | `k8s`, `devops` | P2 |
| DevOps FM | @devops_fm | DevOps-подкаст, K8s, SRE | `devops`, `k8s` | P3 |
| OrangeDevOps | @orange_devops | Сети, мониторинг, IaC, CI/CD, Docker, K8s | `devops`, `k8s` | P3 |
| DevOps&SRE Library | @devops_sre_library | Библиотека книг и статей по DevOps/SRE | `devops`, `k8s` | P3 |
| Завтра облачно (MCS) | @mcs_cloud | Инженерный блог Mail.ru Cloud Solutions | `cloud`, `k8s` | P3 |
| Denis Sexy IT | @denissexy | AI-инструменты и релизы глазами практика | `ai-tools`, `ai` | P2 |
| Борис опять | @boris_again | ML-исследования и индустрия с критической оптикой | `ai` | P2 |
| DL in NLP | @dlinnlp | Статьи и релизы по NLP/LLM | `ai` | P2 |
| Мишин Лернинг | @mishin_learning | Разборы моделей и статей | `ai` | P2 |
| AbstractDL | @abstractDL | Разборы DL-статей простым языком | `ai` | P2 |
| Kali Novskaya | @rybolos_channel | NLP, LLM, alignment — от исследователя | `ai` | P2 |

## Конференции

| Название | URL | Период | Теги | P |
|---|---|---|---|---|
| AI Journey | https://aij.ru/ | Декабрь (Сбер) | `ai` | P3 |
| Data Fest (ODS) | https://ods.ai/ | Ежегодно | `ai` | P3 |
| NeurIPS / ICML / ICLR | — | Ежегодно | `ai` | P3 |
| KubeCon + CloudNativeCon | https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/ | 2 раза в год (EU + NA) | `k8s`, `cloud` | P1 |
| Highload++ | https://highload.ru/ | Осень | `k8s`, `devops`, `general` | P2 |
| DevOps Conf | https://devopsconf.io/ | Весна | `devops`, `k8s` | P2 |
| Deckhouse Conf | https://deckhouse.ru/conf/ | Ежегодно | `k8s` | P2 |
| State of DevOps Russia | https://stateofdevops.ru/ | Ежегодно (3300+ респондентов) | `devops`, `k8s` | P2 |
| PlatformCon | https://platformcon.com/ | Ежегодно (онлайн) | `k8s`, `devops` | P3 |

---

# Обучение, документация и инструменты (reference)

> **Не для сканирования дайджестом.** Это справочный слой для авторов, переводчиков и фактчекеров: официальная документация, инсталляторы, курсы и песочницы. У них нет потока датированных статей, поэтому ресёрчер дайджеста сюда не ходит — но это первоисточники для проверки фактов, версий и терминологии. Потоковые блоги тех же вендоров (GKE, AKS, OpenShift, Cilium/Isovalent, Learnk8s, OTUS и др.) — в основных таблицах выше.

## Официальная документация и обучение Kubernetes

| Название | URL | Что внутри |
|---|---|---|
| Kubernetes Documentation | https://kubernetes.io/docs/home/ | Главный reference: concepts, tasks, setup, API, glossary (текущая + 4 предыдущие версии) |
| Kubernetes Tutorials / Basics | https://kubernetes.io/docs/tutorials/ | Официальный learning track, интерактивный Kubernetes Basics без vendor lock-in |
| Kubernetes Examples | https://github.com/kubernetes/examples | Curated-примеры (SIG Apps), мост между docs и продом |
| Kubernetes Contributor docs | https://www.kubernetes.dev/ | Contributor-side, SIG/WG (блог — в основном каталоге) |
| CNCF Training & Certification | https://www.cncf.io/training/ | Бесплатный Introduction to Kubernetes, траектории сертификации |
| Training on Kubernetes | https://kubernetes.io/training/ | Официальный каталог обучения и партнёров |
| roadmap.sh — Kubernetes | https://roadmap.sh/kubernetes | Guided learning path |

## Инструменты: установка и локальный запуск

| Название | URL | Назначение |
|---|---|---|
| kubeadm | https://kubernetes.io/docs/reference/setup-tools/kubeadm/ | Официальный bootstrap кластеров |
| kOps | https://kops.sigs.k8s.io/ | Production-grade lifecycle self-managed кластеров |
| Kubespray | https://kubespray.io/ | Production-ready раскатка (bare metal, multi-cloud), Ansible |
| kind | https://kind.sigs.k8s.io/ | K8s в Docker: тесты, CI, разработка controllers/operators |
| minikube | https://minikube.sigs.k8s.io/docs/ | Локальный кластер, cross-platform |
| Play with Kubernetes | https://training.play-with-kubernetes.com/ | Browser-песочница (Docker) |
| Killercoda Kubernetes | https://killercoda.com/learn | Browser-сценарии и playground |

## Managed Kubernetes — документация провайдеров

| Провайдер | URL | Контекст |
|---|---|---|
| Google GKE | https://cloud.google.com/kubernetes-engine/docs | product docs, quickstarts, operations, AI/ML (блог GKE — в каталоге) |
| Amazon EKS | https://docs.aws.amazon.com/eks/ | concepts, user guide, API, CLI |
| Amazon EKS Best Practices | https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html | Day-2 production-гайд (применим шире AWS) |
| Azure AKS | https://learn.microsoft.com/azure/aks/ | quickstarts, tutorials, architecture (блог AKS — в каталоге) |
| DigitalOcean Kubernetes | https://docs.digitalocean.com/products/kubernetes/ | concepts/how-to + getting-started туториалы |
| Oracle OKE | https://docs.oracle.com/en-us/iaas/Content/ContEng/home.htm | lifecycle, storage, DR, upgrades, support policy |
| Alibaba ACK | https://www.alibabacloud.com/help/en/ack/ | Asia-centric managed K8s |
| Huawei CCE | https://www.huaweicloud.com/intl/en-us/product/cce.html | enterprise/cloud migration |
| IBM Cloud Kubernetes | https://cloud.ibm.com/docs/containers | docs + learning paths, tutorials |
| Scaleway Kubernetes | https://www.scaleway.com/en/docs/kubernetes/ | европейский cloud-контекст |
| OVHcloud Managed K8s | https://www.ovhcloud.com/en/public-cloud/kubernetes/ | secure setup, load balancer, storage |
| Linode Kubernetes Engine | https://techdocs.akamai.com/cloud-computing/docs/linode-kubernetes-engine | компактный managed-K8s |
| Exoscale SKS | https://community.exoscale.com/reference/api/sks/ | managed control plane, nodepools |
| Yandex Managed K8s (RU/EN) | https://yandex.cloud/docs/managed-kubernetes/ | русскоязычно-доступный managed-K8s, quickstarts |
| Selectel Managed K8s (RU/EN) | https://docs.selectel.ru/en/managed-kubernetes/ | quick start, working-with-cluster, release notes |
| Cloud.ru Managed K8s (RU) | https://cloud.ru/docs/kubernetes-evolution/ | российский провайдер, локальный контекст |
| Timeweb Cloud — туториалы (RU) | https://timeweb.cloud/tutorials/kubernetes | пошаговые инструкции |

## Дистрибутивы и enterprise-платформы — документация

| Название | URL | Контекст |
|---|---|---|
| OpenShift Documentation | https://docs.redhat.com/en/documentation/openshift-container-platform | install/networking/storage/security/disconnected |
| OKD | https://docs.okd.io/ | upstream OpenShift без коммерческой обвязки |
| Rancher | https://rancher.com/docs/ | Rancher, k3s, NeuVector, RKE, multi-cluster/on-prem |
| RKE2 | https://docs.rke2.io/ | hardened-дистрибутив (Rancher/SUSE), security/datacenter |
| VMware Tanzu Kubernetes Grid | https://techdocs.broadcom.com/us/en/vmware-tanzu/standalone-components/tanzu-kubernetes-grid/2-5.html | vSphere/enterprise multi-cluster |
| Mirantis Kubernetes Engine | https://docs.mirantis.com/mke4k/latest/ | enterprise, composable management |
| D2iQ DKP | https://docs.d2iq.com/dkp/ | Day-2, Cluster API, hardening (⚠️ продукт свёрнут после поглощения Nutanix — проверять актуальность) |
| Cilium Docs & Tutorials | https://docs.cilium.io/ | networking, eBPF, observability, security (блог Isovalent — в каталоге) |
| Akuity Docs | https://docs.akuity.io/ | Argo/GitOps application delivery |
| Teleport Kubernetes | https://goteleport.com/docs/enroll-resources/kubernetes-access/introduction/ | secure access, RBAC, audited access |
| Devtron | https://github.com/devtron-labs/devtron | open-source app management платформа (код + docs) |

## Архитектурные справочники

| Название | URL |
|---|---|
| Google Cloud Architecture Center | https://cloud.google.com/architecture |
| Azure Architecture Center — AKS baseline | https://learn.microsoft.com/azure/architecture/reference-architectures/containers/aks/baseline-aks |

## Независимое обучение и туториалы

| Название | URL | Формат |
|---|---|---|
| Learnk8s / LearnKube | https://learnk8s.io/ | гайды, ebook, production readiness review (блог — в каталоге) |
| Baeldung Kubernetes | https://www.baeldung.com/ops/kubernetes-series | серия туториалов: workload, networking, RBAC, storage, Helm |
| Better Stack Kubernetes | https://betterstack.com/community/guides/scaling-docker/kubernetes/ | how-to: kind, minikube, production basics |
| freeCodeCamp Handbook | https://www.freecodecamp.org/news/learn-kubernetes-handbook-devs-startups-businesses/ | beginner-friendly handbook |
| Collabnix KubeLabs | https://collabnix.github.io/kubelabs/ | практический lab-hub |
| Techiescamp | https://blog.techiescamp.com/ | blog + roadmap + GitHub learning path |
| TechWorld with Nana | https://www.techworld-with-nana.com/ | видео-курсы, визуальные объяснения |
| Kube by Example | https://kubebyexample.com/ | hands-on learning paths + видео |
| Kubernetes by Example | https://k8sbyexample.org/ | annotated examples, «learn by example» |
| OTUS — курсы/журнал (RU) | https://otus.ru/journal/ | статьи, открытые уроки, курс platform-on-K8s (блог — в каталоге) |
| Awesome Kubernetes | https://ramitsurana.github.io/awesome-kubernetes/ | curated-список ресурсов экосистемы |

---

# Шаблоны перевода на Хабр

Раздел для режима `purpose=translation-candidates`. Описывает, какие источники переводят чаще всего, и где искать готовые переводы при проверке уникальности (`translation-uniqueness-evaluator`).

## Кто переводит k8s-материалы на Хабр

| Площадка / хаб | URL | Что переводит | Частота переводов |
|----------------|-----|---------------|-------------------|
| Флант (хаб @flant) | https://habr.com/ru/companies/flant/articles/ | Основной переводчик: kubernetes.io/blog, инженерные блоги, личные блоги практиков | Несколько переводов в месяц |
| Southbridge (хаб @southbridge) | https://habr.com/ru/companies/southbridge/articles/ | K8s/DevOps-разборы, реже — переводы | Эпизодически |
| OTUS (хаб @otus) | https://habr.com/ru/companies/otus/articles/ | Туториалы и образовательные переводы | Эпизодически |
| KTS (хаб @kts) | https://habr.com/ru/companies/kts/articles/ | Cilium, CNI, K8s-патерны | Редко |
| Timeweb (хаб @timeweb) | https://habr.com/ru/companies/timeweb/articles/ | eBPF, контейнеры, инфраструктура | Редко |
| MaxiLect, dbraincloud, chislitellab | — | Точечные переводы по узким темам | Очень редко |

> Selectel, Yandex, VK, Сбер — публикуют **свои оригинальные** материалы, переводы делают редко. Их каталог проверять как «похожие RU-материалы», а не как «существующий перевод».

## Источники, которые чаще всего переводят на Хабр (k8s)

Эти источники имеют наивысший шанс быть уже переведёнными. `translation-uniqueness-evaluator` должен проверять их в первую очередь.

| Источник | URL | Тип | Кто переводит | Частота |
|----------|-----|-----|---------------|---------|
| Kubernetes Blog (официальный) | https://kubernetes.io/blog/ | Релизы, KEP, security | Флант | Высокая |
| ITNEXT (Medium) | https://itnext.io/ | Длинные K8s-разборы | Флант | Высокая |
| Isovalent / Cilium Blog | https://isovalent.com/blog/ | eBPF, Cilium, networking | Флант, KTS, Timeweb | Высокая |
| CNCF Blog | https://www.cncf.io/blog/ | Экосистема, проекты | Флант, Southbridge | Средняя |
| Ahmet Alp Balkan | https://ahmet.im/blog/ | K8s controllers, kubectl | Флант | Средняя |
| Christophe Tafani-Dereeper | https://blog.christophetd.fr/ | K8s security, container escapes | Флант | Средняя |
| Datadog Security Labs | https://securitylabs.datadoghq.com/ | K8s/контейнерная безопасность | Флант | Средняя |
| Spotify Engineering | https://engineering.atspotify.com/ | Production K8s в масштабе | Флант | Средняя |
| Dean Lewis (vEducate) | https://veducate.co.uk/ | K8s troubleshooting, finalizers | Флант | Эпизодически |
| Robusta (Natan Yellin) | https://home.robusta.dev/blog | OOMKilled, memory/CPU limits, troubleshooting | Флант | Эпизодически |
| Jérôme Petazzoni | https://jpetazzo.github.io/ | Docker/K8s internals, DNS, сети | Флант | Эпизодически |
| Learnk8s | https://learnk8s.io/blog | Best practices, паттерны | OTUS, Флант | Эпизодически |

## Эвристики для translation-uniqueness-evaluator (k8s)

При проверке уникальности материала на k8s-тематику использовать эти приоритеты:

1. **Поиск перевода в первую очередь:** `site:habr.com/ru/companies/flant {заголовок-перевод}` и `site:habr.com {имя-автора}`
2. **Если автор — Ahmet Alp Balkan, Christophe Tafani-Dereeper, Dean Lewis, Liz Rice, Kelsey Hightower, Ivan Velichko (iximiuz), Natan Yellin (Robusta), Jérôme Petazzoni** — высокая вероятность перевода у Фланта. Проверять обязательно.
3. **Если источник — kubernetes.io/blog или isovalent.com/blog** — высокая вероятность перевода. Проверять и Флант, и Southbridge.
4. **Если источник — KubeCon talk или KubeCon recording** — переводов обычно нет (есть только обзоры конференции). Высокая ценность для перевода.
5. **Если автор не из этого списка и источник новый** — самостоятельная статья от любого RU-комьюнити маловероятна. Аудит уникальности темы важнее перевода-чека.

---

# Поисковые запросы по тегам

## Тег `ai-tools`
- `"AI agent" "new" OR "launch" OR "release"` — новые AI-агенты
- `"AI tool" "new" OR "launch" OR "release"` — новые AI-инструменты
- `"Claude Code" OR "Cursor" OR "Copilot" "update" OR "release"` — обновления AI-кодинга
- `"MCP" "model context protocol" "new" OR "server"` — MCP-экосистема
- `"prompt engineering" "technique" OR "guide" OR "new"` — промпт-инжиниринг
- `"agentic" "workflow" OR "framework" OR "tool"` — агентские фреймворки
- `"LangChain" OR "LangGraph" OR "CrewAI" OR "AutoGPT" "release" OR "update"` — фреймворки агентов
- `"AI-агент" OR "нейросеть" "новый" OR "запуск" site:vc.ru OR site:habr.com` — русские AI-инструменты
- `"промпт" OR "промт" site:habr.com OR site:vc.ru` — промпты на русском
- `"AI coding" "agent" OR "tool" "2026"` — AI для разработки

## Тег `ai`
- `site:openai.com/blog` — новые публикации OpenAI
- `site:anthropic.com/research` — исследования Anthropic
- `site:habr.com "ИИ" OR "нейросети" OR "LLM"` — русские AI-материалы
- `"AI" "launch" OR "release" OR "announce"` — запуски и анонсы

## Тег `k8s`
- `site:kubernetes.io/blog` — официальные K8s-публикации
- `site:cncf.io/blog` — новости CNCF
- `"Kubernetes" "release" OR "update" OR "CVE"` — релизы и безопасность
- `site:habr.com "Kubernetes" OR "k8s"` — русские K8s-материалы
- `"cloud native" "new" OR "launch" OR "CNCF"` — cloud-native экосистема
- `"eBPF" OR "Cilium" OR "Istio" OR "Argo" "release" OR "update"` — ключевые проекты

## Тег `k8s` для `purpose=translation-candidates`

Запросы для сбора англоязычных материалов, пригодных для перевода:

- `site:itnext.io kubernetes deep dive` — длинные K8s-разборы из ITNEXT
- `site:engineering.atspotify.com kubernetes OR backstage` — Spotify production K8s
- `site:securitylabs.datadoghq.com kubernetes` — Datadog Security Labs
- `site:isovalent.com/blog cilium ebpf deep dive` — Isovalent инженерные разборы
- `site:ahmet.im kubernetes controllers` — Ahmet Alp Balkan
- `site:jpetazzo.github.io kubernetes OR dns OR docker` — Jérôme Petazzoni (internals)
- `site:home.robusta.dev kubernetes troubleshooting OR memory` — Robusta (Natan Yellin)
- `site:matduggan.com kubernetes` — Mat Duggan (критические разборы)
- `"kubernetes" "lessons learned" OR "in production"` — практические разборы
- `site:medium.com kubernetes architecture "engineering"` — Medium-разборы
- `site:blog.devops.dev kubernetes deep dive` — DevOps.dev (Medium)
- `site:netflixtechblog.com kubernetes OR containers` — Netflix production
- `site:cloudflare.com kubernetes OR workers OR containers` — Cloudflare edge K8s
- `KubeCon talk recording 2026 architecture` — доклады с конференций

Запросы для проверки существующих переводов (translation-check):

- `site:habr.com/ru/companies/flant "перевод"` — проверка у главного переводчика
- `site:habr.com "{имя автора}"` — проверка по автору
- `site:habr.com "{ключевая фраза заголовка}" перевод` — проверка по теме

---

# Ревизия 2026-09-17

Источники ниже добавлены при ревью модуля дайджестов (CHANGELOG 5.31.0) по известным изданиям и блогам, **без проверки сетью** (среда сборки за прокси): адреса и живость подтверждаются первым живым прогоном «fetch_feeds» (внутренняя автопроверка репозитория, в чате недоступна — проверь этот пункт вручную) и квартальной ревизией (ROADMAP R-140, R-141). Фиды P1/P2 из этого списка занесены в `feeds.yaml` со `status: unverified`.

- The Sequence
- AlphaSignal
- Understanding AI (Timothy B. Lee)
- Don't Worry About the Vase (Zvi)
- Exponential View
- The Gradient
- Stratechery (Ben Thompson)
- AI Snake Oil
- Eugene Yan
- Hamel Husain
- The Register
- SD Times
- The Decoder
- Reuters Technology
- InfoWorld
- SiliconANGLE
- DevClass
- Anthropic News
- Anthropic Engineering
- Google AI Blog
- Google Developers Blog
- Mistral AI News
- Qwen Blog
- xAI News
- Cohere Blog
- Microsoft AI Blog
- AWS Machine Learning Blog
- NVIDIA Technical Blog
- Model Context Protocol Blog
- Cursor Blog
- GitHub Blog
- GitHub Changelog
- LangChain Blog
- LlamaIndex Blog
- vLLM Blog
- Ollama Blog
- JetBrains AI Blog
- OpenAI Developers (changelog)
- Cilium Blog
- CAST AI Blog
- Backstage Blog
- OpenTelemetry Blog
- Grafana Labs Blog
- HashiCorp Blog
- Docker Blog
- Chainguard Unchained
- Wiz Blog
- Kyverno Blog
- Kubeflow Blog
- AWS News Blog
- Microsoft Azure Blog
- OpenInfra Superuser
- Red Hat Developer
- Hacker News
- LMArena Leaderboard
- Artificial Analysis
- SWE-bench Leaderboard
- Kubernetes Releases (GitHub)
- Kubernetes CVE Feed
- Stanford AI Index
- State of AI Report
- Хайтек
- RB.RU
- SecurityLab.ru
- Anti-Malware.ru
- OpenNET
- KTS
- МТС Web Services
- Ozon Tech
- Авито
- Т-Банк
- ITSumma
- Лаборатория Касперского
- Denis Sexy IT
- Борис опять
- DL in NLP
- Мишин Лернинг
- AbstractDL
- Kali Novskaya

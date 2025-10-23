

```mermaid
sequenceDiagram
    participant C as HTTP Client
    participant RC as RecommendationController
    participant RS as RecommendationService
    participant RR as RecommendationRepository
    participant DRS as DynamicRuleService
    participant DRE as DynamicRuleEngine
    participant Cache as Caffeine Cache
    
    Note over C, Cache: Сценарий: Получение рекомендаций
    
    C->>RC: GET /recommendation/{userId}
    RC->>RS: getRecommendations(userId)
    
    RS->>RR: getUserFinancials(userId)
    
    alt Данные в кэше
        RR->>Cache: Получить из кэша
        Cache-->>RR: UserFinancials
    else Данных нет в кэше
        RR->>RR: Выполнить SQL запрос
        RR->>Cache: Сохранить в кэш (10 мин)
        RR-->>RS: UserFinancials
    end
    
    RS->>RS: Применить статические правила
    
    loop Для каждого статического правила
        RS->>Static Rule: applyRuleSet(userId, metrics)
        Static Rule-->>RS: Optional<RecommendationDto>
    end
    
    RS->>DRS: evaluateDynamicRules(userId, metrics)
    
    loop Для каждого динамического правила
        DRS->>DRE: evaluateRule(rule, userId, metrics)
        
        DRE->>DRE: Парсинг JSON условий
        DRE->>RR: Выполнить запросы к БД
        RR-->>DRE: Результаты запросов
        DRE-->>DRS: boolean (правило сработало)
        
        alt Правило сработало
            DRS->>Statistics: incrementTriggerCount()
            DRS->>DRS: Добавить рекомендацию
        end
    end
    
    DRS-->>RS: List<RecommendationDto>
    
    RS->>RS: Агрегировать все рекомендации
    RS-->>RC: RecommendationResponse
    RC-->>C: JSON с рекомендациями
    
    Note over C, Cache: Результат: Персонализированные банковские продукты
```

```mermaid
sequenceDiagram
    participant M as Manager Client
    participant DC as DynamicRuleController
    participant DRS as DynamicRuleService
    participant DRR as DynamicRuleRepository
    participant RSR as RuleStatisticsRepository
    participant DM as DynamicRuleMapper
    participant Val as Validator
    
    Note over M, DM: Сценарий: Создание динамического правила
    
    M->>DC: POST /rule + JSON
    DC->>DRS: createRule(ruleRequest)
    
    DRS->>Val: validateRuleRequest(ruleRequest)
    
    alt Валидация успешна
        Val-->>DRS: OK
        DRS->>DM: toEntity(ruleRequest)
        DM-->>DRS: DynamicRule entity
        
        DRS->>DRR: save(rule)
        DRR-->>DRS: saved rule
        
        DRS->>RSR: createStatisticsEntry(ruleId)
        DRS->>DM: toResponse(entity)
        DM-->>DRS: DynamicRuleResponse
        
        DRS-->>DC: success response
        DC-->>M: 200 OK + rule data
    else Валидация не пройдена
        Val-->>DRS: ValidationException
        DRS-->>DC: error
        DC-->>M: 400 Bad Request
    end
    
    Note over M, DM: Результат: Новое правило создано и готово к использованию
```

**Ключевые сценарии поведения:**

1. **Получение рекомендаций** - основной поток с кэшированием и оценкой правил
2. **Создание динамических правил** - процесс валидации и сохранения новых правил
3. **Оценка динамических правил** - парсинг JSON и выполнение условий в реальном времени

**Особенности поведения:**
- Многоуровневое кэширование агрегированных данных
- Комбинирование статических и динамических правил
- Автоматический сбор статистики срабатывания
- Централизованная обработка ошибок
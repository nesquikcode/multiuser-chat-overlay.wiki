# Вид конфига

Конфиг по умолчанию (0.1.7) имеет такой вид:
```javascript
{
    height: 296,
    width: 384,
    nickname: "user",
    themes: {
        "dark" : {
            base: {
                basecolor: "rgba(18, 18, 18, 0.4)",
                textcolor: "rgba(255, 255, 255, 0.9)",
                font: "Arial, sans-serif",
                fontsize: "12px",
                fontboldness: "0"
            },
            message: {
                author: {
                    background: "none",
                    textcolor: "rgba(255, 255, 255, 0.7)",
                    font: "Arial, sans-serif",
                    fontsize: "12px",
                    fontboldness: "bold"
                },
                content: {
                    background: "none",
                    textcolor: "rgba(255, 255, 255, 0.9)",
                    font: "Arial, sans-serif",
                    fontsize: "12px",
                    fontboldness: "0"
                }
            },
            input: {
                height: "24px",
                width: "100%",
                color: "rgba(255, 255, 255, 0.4)"
            }
        },
        "white" : {
            base: {
                basecolor: "rgba(255, 255, 255, 0.4)",
                textcolor: "rgba(22, 22, 22, 0.9)",
                font: "Arial, sans-serif",
                fontsize: "12px",
                fontboldness: "0"
            },
            message: {
                author: {
                    background: "none",
                    textcolor: "rgba(22, 22, 22, 0.9)",
                    font: "Arial, sans-serif",
                    fontsize: "12px",
                    fontboldness: "bold"
                },
                content: {
                    background: "none",
                    textcolor: "rgba(0, 0, 0, 0.9)",
                    font: "Arial, sans-serif",
                    fontsize: "12px",
                    fontboldness: "0"
                }
            },
            input: {
                height: "24px",
                width: "100%",
                color: "rgba(18, 18, 18, 0.6)"
            }
        }
    },
    activeTheme: "dark",
    typeKeybinds: [
    "'"
    ],
    blurOnEnter: true,
    servers: [],
    autoConnectTo: -1,
    autoReconnect: true,
    safeFormattingRender: true,
    presets: {},
    checkUpdates: true,
    autoUpdate: false,
    loadServerHistoryFrom: 1024,
    maxVisibleMessages: 384,
    onMessageSound: null
}
```

# Значения конфига

* height - высота окна
* width - ширина окна
* nickname - имя пользователя в чате
* themes - список тем в формате "имя":{содержимое}
* activeTheme - выбранная тема
* typeKeybinds - список клавиш (биндов) для изменения фокуса окна (фокус/расфокус оверлея MUCO)
* blurOnEnter - расфокусировать ли окно после отправки сообщения (после нажатия enter)
* servers - список URL серверов для подключения через conl
* autoConnectTo - индекс сервера в servers для автоподключения при запуске MUCO
* autoReconnect - автоматическое переподключение, если соединение с сервером было разорвано
* safeFormattingRender - безопасный рендеринг форматирования markdown/html, не стоит выключать, защищает от рендеринга (и, соответственно, активации) скриптов внутри сообщений (МАКСИМАЛЬНО НЕ РЕКОМЕНДУЕТСЯ ВЫКЛЮЧАТЬ, можно выключить только на проверенных серверах)
* presets - список пресетов в plist, содержит все пресеты, добавленные через padd
* checkUpdates - проверка обновлений MUCO при запуске
* autoUpdate - автоматическое обновление MUCO если найдена новая версия
* loadServerHistoryFrom - индекс сообщения, с которого будет загружена история сервера
* maxVisibleMessages - количество сообщений, видимых в чате
* onMessageSound - звук при новом сообщении в чате (не включая свои и системные)

# Замечания к конфигу
1. Конфиг не имеет сортировки по секциям, так что расположение настроек может выглядеть довольно странным
2. Темы имеют строгую структуру и отвечают за внешний вид MUCO, базовую структуру темы для своих тем лучше копировать с тем по умолчанию
3. safeFormattingRender защищает от выполнения любого внешнего javascript-кода внутри сообщений, это может поломать стиль сообщений и функциональность, если их задумывал пользователь, но на данный момент нет прямой фильтрации вредоносного кода внутри сообщений (и вряд ли появится), при этом, при выключенном safeFormattingRender есть огромный риск повредить как минимум установку MUCO (например - стереть конфиг пользователя), так как WebJS внутри MUCO напрямую связан с процессом
4. loadServerHistoryFrom и maxVisibleMessages нужны для оптимизации, сейчас maxVisibleMessages имеет плохую, но рабочую реализацию, в будущем его принцип работы будет переделан
# HMI UI test Rev00

Дата: 2026-12-02. Статус: Draft. Автор: Codex по поручению Egor, чат HMI.

Исходник: ../FANUC_USA_HMI_Demo_1.optixz, SHA-256 1a2119d587189896edc07e4f2a48fd51f977fbbc9b6226a6d7e82115e88d1f29. Исходник не менялся; побайтовая копия в ../../Backups/2026-12-02_HMI_UserExport_Before_UI_Test_Rev00_Draft.optixz. Это пользовательский offline demo export, не backup действующей машины. IDEVersion.txt: 1.8.1.27-Beta.

## Содержание

Native Optix UI 1280×800: стилизованный Delta robot, conveyor с NumberAnimation, два six-slot buffers, Switch controls. Model/Demo содержит только локальные Boolean MotionEnabled (начально false), Buffer1Filled (true), Buffer2Filled (false). Коммуникационные драйверы не настроены. Демонстрационное движение не является измеренной позой или проверкой технологического цикла. PolyLine1 пользователя сохранена без изменения внутри скрытой Panel OriginalUserSketch.

## Проверка в Optix

1. Сохранить текущий облачный проект. Через стартовый экран Open выбрать импорт проекта из локального файла .optixz. Название кнопки уточнить по доступному меню браузерной версии.
2. Выбрать соседний архив 2026-12-02_FANUC_USA_HMI_Test_Rev00_Draft.optixz. Не заменять исходный demo project. Имя нового проекта внутри архива FANUC_USA_HMI_Test_Rev00.
3. Открыть UI/MainWindow. Проверить Width=1280 и Height=800, отсутствие ошибок в Studio Output.
4. Выбрать Emulator, нажать Play. Motion выключен по умолчанию: продукт неподвижен. Включить Belt motion: продукт должен перемещаться по conveyor и повторять движение; выключить: движение должно прекратиться. Это ожидаемое поведение, пока не подтверждено запуском.
5. Buffer 01 full и Buffer 02 full независимо показывают/скрывают шесть цветных rolls. Проверить оба состояния каждого Switch.
6. Закрыть Emulator, сохранить, повторно открыть. Прислать screenshot результата и Studio Output, если есть ошибки.

## Результат локальной проверки

ZIP CRC и синтаксис 23 YAML файлов проверены Python/PyYAML. Проверены границы native объектов, пустой CommDrivers и сохранение пользовательского объекта. Optix build/import/runtime здесь НЕ выполнены; статус PENDING. Static SVG preview получен из тех же координат YAML и не является screenshot Optix.

Rollback: открыть исходный архив или его backup. Ничего не загружать на оборудование в рамках этого UI test.

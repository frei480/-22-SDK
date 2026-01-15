

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IDocumentFrame ](idocumentframe.md) > [IDocumentFrame - методы ](idocumentframe_methods.md) ZoomPrevNextOrAll - Отобразить предыдущий/следующий масштаб или показать весь документ | Scroll [ [ [ ](idocumentframe_unconvertcoordinates.md "К следующему разделу")](idocumentframe_methods.md "На уровень выше")](idocumentframe_zoom.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocumentframe.md)

Синтаксис Automation:

void ZoomPrevNextOrAll (long Type);

Синтаксис COM:

HRESULT ZoomPrevNextOrAll ([in]ZoomTypeEnum type);

Входные параметры:

| type | \- тип изменения масштаба из перечисления [ZoomTypeEnum.](zoomtypeenum.md) |
| --- | --- |
  
Примечание:

1\. Установка следующего масштаба возможно только после отката к предыдущему масштабу.

2\. Метод работает в полном объеме только для графических документов. Для документов-моделей работает только режим ksZoomAll (Показать весь документ).

3\. В текстовом документе и в спецификации метод не работает.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
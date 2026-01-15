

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IDocumentFrame ](idocumentframe.md) > [IDocumentFrame - методы ](idocumentframe_methods.md) Zoom - Увеличить масштаб окна рамкой | Scroll [ [ [ ](idocumentframe_zoomprevnextorall.md "К следующему разделу")](idocumentframe_methods.md "На уровень выше")](idocumentframe_setzoomscale.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocumentframe.md)

Синтаксис Automation:

void Zoom (double x1, double y1, double x2, double y2);

Синтаксис COM:

HRESULT Zoom ([in]double x1, [in]double y1, [in]double x2, [in]double y2);

Входные параметры:

| x1, y1 | \- координаты (в СК вида) первой точки диагонали рамки, |
| --- | --- |
| x2, y2 | \- координаты (в СК вида) второй точки диагонали рамки. |
  
Примечание:

1\. Метод позволяет растянуть часть документа, заданную рамкой, во все окно.

2\. Метод работает только для графических документов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |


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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [Интерфейс IDocumentFrame ](idocumentframe.md) > [IDocumentFrame - методы ](idocumentframe_methods.md) GetZoomScale - Получить масштаб и центр окна документа | Scroll [ [ [ ](idocumentframe_iskompascommandcheck.md "К следующему разделу")](idocumentframe_methods.md "На уровень выше")](idocumentframe_getworkarearect.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocumentframe.md)

Синтаксис Automation:

void GetZoomScale (double* x, double* y, double* scale);

Синтаксис COM:

HRESULT GetZoomScale ([out]double* x, [out]double* y, [out]double* scale);

Выходные параметры:

| x, y | \- координаты (в СК вида) точки центра изменения масштаба, |
| --- | --- |
| scale | \- коэффициент изменения масштаба изображения. |
  
Примечание:

1\. Метод позволяет получить текущий масштаб отображения документа в окне с центром в точке х, у (точка х, у в центре окна).

2\. Метод работает только для графических документов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
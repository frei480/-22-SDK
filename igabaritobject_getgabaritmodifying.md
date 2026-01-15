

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Окна документа ](ba1782194.md) > [OpenGL ](ba1848735.md) > [Интерфейс IGabaritObject ](igabaritobject.md) > [IGabaritObject - методы ](igabaritobject_methods.md) GetGabaritModifying - Изменился ли габарит документа | Scroll [ [ [ ](ksglobject.md "К следующему разделу")](igabaritobject_methods.md "На уровень выше")](igabaritobject_getcurrentgabarit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](igabaritobject.md)

Синтаксис Automation:

BOOL GetGabaritModifying();

Синтаксис COM:

HRESULT GetGabaritModifying ([out, retval]VARIANT_BOOL * DocGabaritModify);

Возвращаемое значение:

| TRUE | \- габарит документа изменен, |
| --- | --- |
| FALSE | \- габарит документа не изменен. |
  
Примечание:

В момент отработки события Определение габаритов документа метод позволяет узнать менялся ли габарит документа или нет.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
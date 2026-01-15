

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


| [API интерфейсов. Версия 7](applicate.md) > [Печать ](bh1473974.md) > [Интерфейс IPrintJob ](iprintjob.md) > [IPrintJob - методы ](iprintjob_methods.md) ShowPreviewWindow - Показать окно предварительного просмотра перед печатью | Scroll [ [ [ ](iprintjob_specialexecute.md "К следующему разделу")](iprintjob_methods.md "На уровень выше")](iprintjob_save.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iprintjob.md)

Синтаксис Automation:

BOOL ShowPreviewWindow();

Синтаксис COM:

HRESULT ShowPreviewWindow( BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечания:

1\. Метод позволяет показать окно предварительного просмотра перед печатью с текущим состоянием задания на печать.

2\. После закрытия окна предварительного просмотра задание на печать очищается, аналогично вызову метода [IPrintJob::Clear](iprintjob_clear.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |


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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Оформление чертежа ](cm1738404.md) > [Функции оформления чертежа ](draft_design_fncts_common.md) ksGetDocumentPagesCount - Получить количество листов документа | Scroll [ [ [ ](ksrebuilddocument.md "К следующему разделу")](draft_design_fncts_common.md "На уровень выше")](ksgetzonaw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetDocumentPagesCount](ksdocument2d_ksgetdocumentpagescount.md).

Синтаксис:

int ksGetDocumentPagesCount (reference pDoc);

Входные параметры:

| pDoc | \- указатель на документ. |
| --- | --- |
  
Возвращаемое значение:

|  | \- количество листов документа. |
| --- | --- |
  
Примечание:

Если pDoc = 0, метод вызывается для текущего документа.

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
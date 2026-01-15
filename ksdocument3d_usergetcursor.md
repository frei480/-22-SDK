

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) UserGetCursor - Запустить процесс указания местоположения точки | Scroll [ [ [ ](ksdocument3d_usergetplacementandentity.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_updatedocumentparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

BOOL UserGetCursor (BSTR prompt, double * x, double * y, double * z);

Синтаксис COM:

BOOL UserGetCursor (LPOLESTR prompt, double * x, double * y, double * z);

Входные параметры:

| promt | \- строка подсказки для пользователя. |
| --- | --- |
  
Выходные параметры:

| x | \- координата x точки, указанной пользователем, |
| --- | --- |
| y | \- координата y точки, указанной пользователем, |
| z | \- координата z точки, указанной пользователем. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения (пользователь указал точку). |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |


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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) ksPlacementEx - Запрос к системе на получение координат точки и угла | Scroll [ [ [ ](ksdocument2d_kspointfrommtr.md "К следующему разделу")](ksdocument2d_methods.md "На уровень выше")](ksdocument2d_ksplacement.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [PlacementEx](placementex.md).

Синтаксис Automation:

long ksPlacementEx (LPDISPATCH info,

double* x,

double* y,

double* angle,

LPDISPATCH phantom,

LPDISPATCH processParam);

Входные параметры:

| info | \- указатель на интерфейс параметров запроса к системе [ksRequestInfo](ksrequestinfo.md), |
| --- | --- |
| phantom | \- указатель на интерфейс фантома [ksPhantom](ksphantom.md), |
| processParam | \- указатель на интерфейс параметров процесса [IProcessParam](iprocessparam.md). |
  
Выходные параметры:

| x, y | \- возвращаемые координаты точки. |
| --- | --- |
| angle | \- возвращаемое значение угла. |
  
Возвращаемое значение:

| -1 | \- если указана точка, |
| --- | --- |
| 0 | \- отказ (Esc), идентификатор выбранной команды из командной строки или меню, определенный в файле ресурсов. |
  
Примечание:

Возможные варианты (команды) задаются в строке commands интерфейса [ksRequestInfo](ksrequestinfo.md) и разделяются восклицательными знаками или пробелами. Если вместо строки в качестве параметра передать идентификатор меню из файла ресурсов, то соответствующее меню будет выдано в окне приглашений. Если функция обратной связи ksRequestInfo не определена, то действие метода прекращается после первого шага.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
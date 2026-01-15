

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Составные объекты ](bt1730612.md) ksSetMacroParam - Записать параметры макроэлемента | Scroll [ [ [ ](ksdocument2d_kssetmacroplacement.md "К следующему разделу")](bt1730612.md "На уровень выше")](ksdocument2d_ksgetmacroplacementex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksSetMacroParam](kssetmacroparam.md)

Синтаксис Automation:

long ksSetMacroParam (long ref,

LPDISPATCH userPars,

bool dblClickOff,

bool hotpoints,

bool externEdit );

Входные параметры:

| ref | \- указатель на макроэлемент, |
| --- | --- |
| userPars | \- указатель на интерфейс [ksUserParam](ksuserparam.md), |
| dblClickOff | \- признак редактирования по двойному щелчку: TRUE - выключено, FALSE - включено, |
| hotpoints | \- признак наличия интерфейса характерных точек: TRUE - интерфейс характерных точек включен, FALSE - выключен, |
| externEdit | признак наличия интерфейса внешнего управления: TRUE - интерфейс внешнего управления включен, FALSE - выключен. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Метод записывает в указанный макроэлемент параметры редактирования: имя файла библиотеки, имя библиотеки и номер функции, предназначенной для редактирования данного макроэлемента. Получить значения параметров макроэлемента можно, используя метод [ksDocument2D::ksGetMacroParam](ksdocument2d_ksgetmacroparam.md).

2\. При необходимости в параметрах макроэлемента можно дополнительно сохранить пользовательские данные (допустимы все типы данных, кроме указателей), задав [ksUserParam::userParams](ksuserparam_userparams.md) или [ksUserParam::SetUserArray](ksuserparam_setuserarray.md).

3\. При значениях параметров [ksUserParam::fileName](ksuserparam_filename.md) = 0, [ksUserParam::libName](ksuserparam_libname.md) = 0, [ksUserParam::number](ksuserparam_number.md)=-1 в макроэлементе сохраняется в качестве редактирующей та функция, которая вызвала метод ksSetMacroParam.

4\. При обработке событий это правило не действует и в макро прописываются имя той библиотеки и ее файла, которая была использована непосредственно перед этим событием. Поэтому при создании макроэлемент по событию необходимо явно задавать имя библиотеки, имя файла и номер функции.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
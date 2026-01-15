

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Составные объекты ](bt1730612.md) ksGetMacroParam - Получить параметры макроэлемента | Scroll [ [ [ ](ksdocument2d_ksgetmacroplacement.md "К следующему разделу")](bt1730612.md "На уровень выше")](ksdocument2d_ksopenmacro.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [GetMacroParam](getmacroparam.md).

Синтаксис Automation:

long ksGetMacroParam (long ref, LPDISPATCH userPars);

Входные параметры:

| ref | \- указатель на макроэлемент, |
| --- | --- |
| userPars | \- указатель на интерфейс [ksUserParam](ksuserparam.md). |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Дополнительные параметры редактирования предварительно задаются функцией [ksDocument2D::ksSetMacroParam](ksdocument2d_kssetmacroparam.md).

2\. При ref = 0 выдаются параметры макроэлемента, редактирование которого производится в данный момент (если таковой имеется).

3\. Способ получения пользовательских данных (userPars) должен совпадать со способом их сохранения (void*, SAFEARRAY, или [DynamicArray](ksdynamicarray.md)) через [ksDocument2D::ksSetMacroParam](ksdocument2d_kssetmacroparam.md).

•Если пользовательские данные были сохранены через SAFEARRAY (userPars), то перед их получением нужно создать SAFEARRAY соответствующего размера (размер данных можно определить при помощи [ksDocument2D::ksGetMacroParamSize](ksdocument2d_ksgetmacroparamsize.md)).

•Если пользовательские данные были сохранены через [ksUserParam::SetUserArray](ksuserparam_setuserarray.md), то перед их получением нужно создать UserArray, аналогичный по структуре используемому при сохранении, и передать его в [ksUserParam::SetUserArray](ksuserparam_setuserarray.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
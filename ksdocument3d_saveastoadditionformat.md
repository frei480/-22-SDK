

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [ksDocument3D, IDocument3D - методы ](ksdocument3d_methods.md) SaveAsToAdditionFormat - Сохранить модель в файле формата SAT, XT, STEP, IGES, VRML, STL | Scroll [ [ [ ](ksdocument3d_saveastorasterformat.md "К следующему разделу")](ksdocument3d_methods.md "На уровень выше")](ksdocument3d_saveasex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument3d.md)

Синтаксис Automation:

BOOL SaveAsToAdditionFormat (BSTR fileName,

LPDISPATCH additionPar);

Синтаксис COM:

BOOL SaveAsToAdditionFormat (LPOLESTR fileName,

LPADDITIONFORMATPARAM additionPar );

Входные параметры:

| fileName | \- полное имя файла, в который сохраняется модель, |
| --- | --- |
| additionPar | \- указатель на интерфейс [ksAdditionFormatParam](ksadditionformatparam.md) или [IAdditionFormatParam](ksadditionformatparam.md), определяющий параметры записи в дополнительный формат. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
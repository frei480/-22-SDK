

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект модели (Интерфейсы ksEntity и IEntity) ](bw1897880.md) > [Интерфейсы ksEntity и iEntity - Интерфейс элемента модели (оси, плоскости, формообразующего элемента) ](ksentity.md) > [Интерфейсы поверхностей ](nt_surface.md) > [Интерфейс макроэлемента (ksMacro3DDefinition, IMacro3DDefinition) ](ksmacro3ddefinition.md) > [IMacro3DDefinition - методы ](ksmacro3ddefinition_methods.md) GetUserParam - Получить параметры пользователя | Scroll [ [ [ ](ksmacro3ddefinition_getuserparamsize.md "К следующему разделу")](ksmacro3ddefinition_methods.md "На уровень выше")](ksmacro3ddefinition_getuserlibraryname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksmacro3ddefinition.md)

Синтаксис Automation:

BOOL GetUserParam (LPDISPATCH userPars);

Выходные параметры:

| userPars | \- указатель на интерфейс пользовательских параметров [ksUserParam](ksuserparam.md). |
| --- | --- |
  
Синтаксис COM:

BOOL GetUserParam (void *value,

unsigned int size);

Входные параметры:

| value | \- указатель на пользовательскую структуру параметров, |
| --- | --- |
| size | \- размер структуры параметров. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Способ получения пользовательских данных (userPars) должен совпадать со способом их сохранения (void*, SAFEARRAY, или [DynamicArray](ksdynamicarray.md)) через [ksMacro3DDefinition::SetUserParam](ksmacro3ddefinition_setuserparam.md).

– Если пользовательские данные были сохранены через SAFEARRAY (userPars), то перед их получением нужно создать SAFEARRAY соответствующего размера (размер данных можно определить при помощи [ksMacro3DDefinition::GetUserParamSize](ksmacro3ddefinition_getuserparamsize.md)).

– Если пользовательские данные были сохранены через [ksUserParam::SetUserArray](ksuserparam_setuserarray.md), то перед их получением нужно создать UserArray, аналогичный по структуре используемому при сохранении, и передать его в [ksUserParam::SetUserArray](ksuserparam_setuserarray.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
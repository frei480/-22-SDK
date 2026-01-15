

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) Параметры, определяемые пользователем (Интерфейс ksUserParam) | Scroll [ [ [ ](ksuserparam_props.md "К следующему разделу")](ksdocument2d.md "На уровень выше")](ksltvariant_init.md "К предыдущему разделу") |
| --- | --- |
  
Интерфейс пользовательских параметров.

Примечания:

Указатель на интерфейс можно получить при помощи метода [KompasObject::GetParamStruct](kompasobject_getparamstruct.md).

Интерфейс используется для передачи массива пользовательских данных:

1\. Установить/получить массив значений ячеек таблицы атрибутов.

Смотрите: [ksAttributeParam::SetValues](ksattributeparam_setvalues.md), [ksAttributeParam::GetValues](ksattributeparam_getvalues.md).

2\. Установить/получить значение ячейки в таблице атрибута.

Смотрите: [ksAttributeObject::ksSetAttrValue](ksattributeobject_kssetattrvalue.md), [ksAttributeObject::ksSetAttrValue](ksattributeobject_kssetattrvalue.md).

3\. Установить/получить данные строки в таблице атрибута.

Смотрите: [ksAttributeObject::ksGetAttrRow](ksattributeobject_ksgetattrrow.md), [ksAttributeObject::ksSetAttrRow](ksattributeobject_kssetattrrow.md).

4\. Добавить строку к табличному атрибуту.

Смотрите: [ksAttributeObject::ksAddAttrRow](ksattributeobject_ksaddattrrow.md).

5\. Установить/получить пользовательские параметры макроэлемента.

Смотрите: [ksDocument2D::ksSetMacroParam](ksdocument2d_kssetmacroparam.md) , [ksDocument2D::ksGetMacroParam](ksdocument2d_ksgetmacroparam.md).

6\. Получить запись из базы данных.

Смотрите: [ksDataBaseObject::ksReadRecord](ksdatabaseobject_ksreadrecord.md).

7\. Изменить значение компоненты в колонке.

Смотрите: [ksSpecification::ksSpcChangeValue](ksspecification_ksspcchangevalue.md).

8\. Установить/получить пользовательские параметры компоненты (модели подсборки).

9\. Установить/получить пользовательские параметры макроэлемента 3D.

Смотрите: [ksMacro3DDefinition::SetUserParam](ksmacro3ddefinition_setuserparam.md), [ksMacro3DDefinition::GetUserParam](ksmacro3ddefinition_getuserparam.md).

10\. Для поддержки Unicode в интерфейс [ksLtVariant](ksltvariant.md) добавлено свойство [ksLtVariant::wstrVal](ksltvariant_wstrval.md) .В динамический массив для строковых данных требуется добавлять однотипные типы строковых параметров. Они должны быть или все типа ltv_WStr или все типа ltv_Str. Это критично при работе с атрибутами.

При получении пользовательских параметров требуется использовать тот же тип, что и при записи параметров. При работе с базой данных при создании отношения с помощью функции [ksDataBaseObject::ksRChar](ksdatabaseobject_ksrchar.md) требуется в массив добавить ksLtVariant с типом ltv_Str. При использовании функции [ksDataBaseObject::ksRCharW](ksdatabaseobject_ksrcharw.md) требуется добавить ksLtVariant с типом ltv_WStr.

11\. Одновременное использование методов [ksUserParam::userParams](ksuserparam_userparams.md) и [ksUserParam::GetUserArray](ksuserparam_getuserarray.md) и [ksUserParam::SetUserArray](ksuserparam_setuserarray.md) не допускается.

Смотрите также: [KompasObject](kompasobject.md)

Подразделы:

[ksUserParam - свойства ](ksuserparam_props.md)

[ksUserParam - методы ](ksuserparam_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
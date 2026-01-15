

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IParametriticConstraint ](iparametriticconstraint.md) > [IParametriticConstraint - методы ](iparametriticconstraint_methods.md) Delete - Удалить ограничение | Scroll [ [ [ ](idrawingobject1.md "К следующему разделу")](iparametriticconstraint_methods.md "На уровень выше")](iparametriticconstraint_create.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparametriticconstraint.md)

Синтаксис Automation:

BOOL Delete();

Синтаксис COM:

HRESULT Delete([out, retval] VARIANT_BOOL* pVal);

Возвращаемое значение:

| TRUE | \- параметрическое ограничение удалено, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод удаляет описание ограничение. Значение свойства [IParametriticConstraint::Valid](iparametriticconstraint_valid.md) становится равным FALSE (ограничение недействительно).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
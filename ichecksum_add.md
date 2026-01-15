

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


| [API интерфейсов. Версия 7](applicate.md) > [Менеджер библиотек ](library_maneger.md) > [Интерфейс ICheckSum ](ichecksum.md) > [ICheckSum - методы ](ichecksum_methods.md) Add - Добавить параметр к контрольной сумме | Scroll [ [ [ ](ichecksum_addinterface.md "К следующему разделу")](ichecksum_methods.md "На уровень выше")](ichecksum_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ichecksum.md)

Синтаксис Automation:

void Add (VARIANT value, BOOL order);

Синтаксис COM:

HRESULT Add (VARIANT value, VARIANT_BOOL order);

Входные параметры:

| value | \- добавляемое значение, |
| --- | --- |
| order | \- формировать суммарную контрольную сумму значений: TRUE - с учетом порядка следования значений, FALSE - без учета порядка следования значений. |
  
Примечание:

Параметр value может принимать значения следующих типов:

•VT_INT,

•VT_I2,

•VT_I4,

•VT_R4,

•VT_R8,

•VT_UI1,

•VT_UINT,

•VT_BOOL,

•VT_BSTR,

•VT_ARRAY | VT_UI1.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
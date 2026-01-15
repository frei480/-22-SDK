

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IParametriticConstraint ](iparametriticconstraint.md) > [IParametriticConstraint - свойства ](iparametriticconstraint_props.md) Partner - Второй объект или массив SAFEARRAY объектов для установки ограничения | Scroll [ [ [ ](iparametriticconstraint_partnerindex.md "К следующему разделу")](iparametriticconstraint_props.md "На уровень выше")](iparametriticconstraint_minutes.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparametriticconstraint.md)

Тип данных: VARIANT (VT_ARRAY | VT_DISPATCH) или VT_DISPATCH

Синтаксис Automation:

| Partner = iObject.Partner | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Partner = Partner | Установить свойство ([* ](1.md)) |
| Partner = iObject.GetPartner() | Получить свойство ([**](2.md)) |
| iObject.SetPartner(Partner) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Partner = iObject->get_Partner() | Получить свойство |
| --- | --- |
| iObject->put_Partner(Partner) | Установить свойство |
  
Примечание:

1\. Свойство позволяет установить и получить второй объект. SAFEARRAY используется только для ограничения "Ассоциативная связь"(ksCAssociation). Например, для углового размера ассоциативная связь может быть установлена на два отрезка, между которыми установлен размер.

2\. Изменение параметра возможно на этапе создания ограничения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
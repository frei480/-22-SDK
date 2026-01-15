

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров обозначений ](ch1786244.md) > [Стрелка направления взгляда (Интерфейс ksViewPointerParam) ](ksviewpointerparam.md) > [ksViewPointerParam - методы ](ksviewpointerparam_methods.md) SetpTextline - Установить указатель на интерфейс динамического массива компонент текста ksDynamicArray типа TEXT_ITEM_ARR | Scroll [ [ [ ](ksremoteelementparam.md "К следующему разделу")](ksviewpointerparam_methods.md "На уровень выше")](ksviewpointerparam_init.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksviewpointerparam.md)

Синтаксис Automation:

BOOL SetpTextline (LPDISPATCH pTextline);

Входной параметр:

| pTextline | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) компонент текста типа TEXT_ITEM_ARR. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

Массив используется при [ksViewPointerParam::type](ksviewpointerparam_type.md) = 1 (т.е. при способе задания надписи на линии).

Смотрите также: [ksTextItemParam](kstextitemparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
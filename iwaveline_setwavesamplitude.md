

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Интерфейс IWaveLine ](iwaveline.md) > [IWaveLine - методы ](iwaveline_methods.md) SetWavesAmplitude - Задать представление амплитуды волн | Scroll [ [ [ ](bb2356896.md "К следующему разделу")](iwaveline_methods.md "На уровень выше")](iwaveline_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iwaveline.md)

Синтаксис Automation:

BOOL SetWavesAmplitude( BOOL Representation,

double NewVal )

Синтаксис COM:

HRESULT SetWavesAmplitude( BOOL Representation,

double NewVal,

BOOL * Result );

Входные параметры:

| Representation | \- TRUE - амплитуда задана в абсолютных значениях, FALSE - в процентах, |
| --- | --- |
| NewVal | \- значение амплитуды. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет задать представление амплитуды волн.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
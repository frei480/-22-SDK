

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


| » Нет разделов более высокого уровня « ksPolylineEx - пример использования | Scroll |
| --- | --- |
  
PolylineParamEx par;

::memset(&par, 0, sizeof(PolylineParamEx));

par.pMathPoint = ::CreateArray(POINT_ARR, 0);

MathPointParam p;

p.x = 0;

p.y = 0;

::AddArrayItem(par.pMathPoint, -1, &p, sizeof(p));

p.x = 100;

p.y = 0;

::AddArrayItem(par.pMathPoint, -1, &p, sizeof(p));

p.x = 150;

p.y = 100;

::AddArrayItem(par.pMathPoint, -1, &p, sizeof(p));

p.x = 0;

p.y = 100;

::AddArrayItem(par.pMathPoint, -1, &p, sizeof(p));

par.style = 1;

par.closed = 1;

reference line = ::ksPolylineEx(&par);

if (line) {

::Message("Изменим стиль");

::memset(&par, 0, sizeof(PolylineParamEx));

::GetObjParam(line, &par, sizeof(par), ALLPARAM);

par.style = 3;

::SetObjParam(line, &par, sizeof(par), ALLPARAM);

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
+++
title = "Transportation Guide · GPEML 2027"
description = "How to get to the Sheraton Shenyang South City Hotel from Taoxian Airport and Shenyang, Shenyang North and Shenyang South railway stations by taxi, metro or bus."
[build]
  list = "never"
  render = "always"

[params]
titlepair = ["Transportation Guide", "交通指南"]
instructions = ["Show this address to your driver or copy it into a ride-hailing app. Use the pickup point shown in the app.", "请向司机出示下方地址，或复制到网约车应用。网约车上车点以应用内定位为准。"]
timing = ["Driving times exclude waiting for a car. Public transport estimates include the walk to the hotel. Allow extra time during rush hour or in bad weather.", "打车时间不含候车，公共交通预计用时包含步行到酒店的时间。早晚高峰或天气不佳时，请预留更多时间。"]
late = ["For late arrivals, check the last train or bus before leaving the terminal. If service has ended, follow the taxi signs (出租车) or book a ride to the hotel.", "夜间抵达时，请先确认地铁或公交末班车时间。若已停运，可按“出租车”标识前往乘车点，或预约网约车直达酒店。"]

[[params.journeys]]
id = "airport"
short = ["Taoxian Airport", "桃仙机场"]
origin = ["From Shenyang Taoxian International Airport (SHE)", "从沈阳桃仙国际机场（SHE）出发"]
road = ["About 10–12 km · 15–25 min", "约 10–12 公里 · 15–25 分钟"]
pickup = ["After collecting your bags at Terminal 3, follow the taxi signs to the queue outside the arrivals hall.", "在 T3 航站楼提取行李后，沿“出租车”标识前往到达大厅外的出租车候车区。"]
mode = ["Metro · Line 2", "地铁 2 号线"]
duration = ["Allow 35–45 min · Direct", "预计 35–45 分钟 · 无需换乘"]
steps = [
  ["Follow the metro signs from the arrivals hall to Taoxian Airport station (桃仙机场).", "从到达大厅按地铁标识步行至桃仙机场站。"],
  ["Take Line 2 toward Putianlu (蒲田路). Ride four stops to Shengbowuguan (省博物馆), just after Zhongyanggongyuan (中央公园).", "乘 2 号线（蒲田路方向），经过 4 站，在中央公园站的下一站省博物馆站下车。"]
]

[[params.journeys]]
id = "shenyang"
short = ["Shenyang Station", "沈阳站"]
origin = ["From Shenyang Railway Station (沈阳站)", "从沈阳站出发"]
road = ["About 17 km · 30–45 min", "约 17 公里 · 30–45 分钟"]
pickup = ["Head for East Square (东广场). The taxi pickup area is on level B2, on the same level as the railway exit.", "按东广场方向出站，在地下二层沿“出租车”标识前往同层上客区。"]
mode = ["Metro · Lines 1 and 2", "地铁 1 号线换乘 2 号线"]
duration = ["Allow 60–75 min · One transfer", "预计 60–75 分钟 · 换乘 1 次"]
steps = [
  ["At the East Square exit, take the escalator down to the metro concourse on B3.", "从东广场地下二层出站口乘扶梯下至地下三层地铁站厅。"],
  ["Take Line 1 toward Shuangma (双马) for three stops to Qingniandajie (青年大街).", "乘 1 号线（双马方向），经过 3 站至青年大街站。"],
  ["Stay inside the station and transfer to Line 2 toward Taoxian Airport (桃仙机场). Ride 12 stops to Shengbowuguan (省博物馆).", "在站内换乘 2 号线（桃仙机场方向），经过 12 站，在省博物馆站下车。"]
]

[[params.journeys]]
id = "north"
short = ["Shenyang North", "沈阳北站"]
origin = ["From Shenyang North Railway Station (沈阳北站)", "从沈阳北站出发"]
road = ["About 17–18 km · 30–45 min", "约 17–18 公里 · 30–45 分钟"]
pickup = ["From the South Square (南广场) exits, follow the underground passage to the taxi rank beneath the square.", "从南广场方向出站，沿地下通道内的“出租车”标识前往南广场地下出租车乘降站。"]
mode = ["Metro · Line 2", "地铁 2 号线"]
duration = ["Allow 55–70 min · Direct", "预计 55–70 分钟 · 无需换乘"]
steps = [
  ["Follow signs for Metro Line 2 at Shenyang North Railway Station (沈阳北站).", "出站后按地铁 2 号线标识进入沈阳北站地铁站。"],
  ["Board a train toward Taoxian Airport (桃仙机场). Stay on Line 2 for 15 stops and get off at Shengbowuguan (省博物馆), one stop after Shenzhongdajie (沈中大街).", "乘 2 号线（桃仙机场方向），经过 15 站，在沈中大街站的下一站省博物馆站下车。"]
]

[[params.journeys]]
id = "south"
short = ["Shenyang South", "沈阳南站"]
origin = ["From Shenyang South Railway Station (沈阳南站)", "从沈阳南站出发"]
road = ["About 7–8 km · 15–25 min", "约 7–8 公里 · 15–25 分钟"]
pickup = ["Follow the taxi signs from the railway exit to the underground taxi rank. For a ride booked by app, confirm the pickup area with your driver.", "出站后按“出租车”标识前往地下出租车乘降站。若使用网约车，请与司机确认上车区域。"]
mode = ["Bus 108", "公交 108 路"]
duration = ["Allow 40–60 min · Direct", "预计 40–60 分钟 · 无需换乘"]
steps = [
  ["Follow the bus signs to Shenyang South Railway Station Bus Hub (沈阳南站公交枢纽).", "按公交指引步行至沈阳南站公交枢纽。"],
  ["Take bus 108 toward Changqingjie Quanyuan Yilu (长青街泉园一路). Get off at Lücheng Quanyuncun (绿城全运村).", "乘 108 路（长青街泉园一路方向），在绿城全运村站下车。"],
  ["Walk about 150 m to the hotel entrance. If arriving in the evening, check the last bus before heading to the hub.", "下车后步行约 150 米即到酒店。傍晚到站时，建议先查好末班车时间再前往公交枢纽。"]
]
+++

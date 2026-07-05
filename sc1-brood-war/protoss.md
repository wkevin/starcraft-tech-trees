```mermaid
graph TD
    %% ================= 颜色与样式定义 =================
    %% 基础/防御建筑 (Nexus, Cannon, Battery) - 中蓝细边
    classDef build fill:#1f77b4,color:white,stroke-width:0px;
    %% 造兵建筑 (Gateway, Robo, Star) - 深蓝粗实线,核心生产单位
    classDef producer fill:#1f4e79,color:#fff,stroke-width:0px;
    %% 升级建筑 (Forge, Cyber, Adun, Archive, RoboBay, Obs, Fleet, Tribunal) - 中蓝虚线,辅助强化
    classDef upgrade fill:#5b9bd5,color:#fff,stroke-width:0px;
    classDef mergeUnit fill:#d62728,color:white,stroke-width:0px,rx:15px,ry:15px;

    %% ================= 融合后的节点定义 =================
    %% 使用 <div style="white-space: nowrap; min-width: 220px;"> 强制不换行并设定最小宽度
    %% 内部的兵种列表使用 <div style="text-align: left;"> 让其左对齐，视觉更规整

    Nexus["星灵枢纽 (Nexus)<hr><div style='text-align: left;'>🟩 探机 (Probe)</div></div>"]:::build
    Forge["锻造炉 (Forge)<hr><div style='text-align: left;'>🔸 护盾(Shield)<br>🔸 地防(Armor)<br>🔸 地攻(Weapon)</div></div>"]:::upgrade
    Cannon["光子炮台 (Photon Cannon)</div>"]:::build
    Battery["护盾电池 (Shield Battery)</div>"]:::build

    Gateway["<div style='white-space: nowrap; min-width: 220px;'>传送门 (Gateway)<hr><div style='text-align: left;'>🟩 狂热者 (Zealot)<br>🟩 龙骑士 (Dragoon) 🔒<br>🟩 高阶圣堂 (High Templar) 🔒<br>🟩 暗影圣堂 (Dark Templar) 🔒</div></div>"]:::producer

    Cyber["<div style='white-space: nowrap; min-width: 220px;'>控制核心 (Cyber Core)<hr><div style='text-align: left;'>🔸 空军攻防 (Air W/A)<br>🔸 奇点充能 (Dragoon Range)</div></div>"]:::upgrade
    Adun["亚顿城塞 (Citadel of Adun)<hr><div style='text-align: left;'>🔸 腿部强化 (Zealot Speed)</div></div>"]:::upgrade
    Archive["<div style='white-space: nowrap; min-width: 220px;'>圣堂档案馆 (Templar Archives)<hr><div style='text-align: left;'>🔸 幽能风暴/幻象 (Storm/Hallu)<br>🔸 精神控制/大漩涡 (MC/Maelstrom)</div></div>"]:::upgrade

    Robo["机械基地 (Robotics Facility)<hr><div style='text-align: left;'>🟩 运输机 (Shuttle)<br>🟩 金甲虫 (Reaver) 🔒<br>🟩 观察者 (Observer) 🔒</div></div>"]:::producer
    RoboBay["<div style='white-space: nowrap; min-width: 220px;'>机械支援湾 (Robo Support Bay)<hr><div style='text-align: left;'>🔸 反重力驱动 (Shuttle Speed)<br>🔸 甲虫载弹/伤害 (Scarab Up)</div></div>"]:::upgrade
    Obs["<div style='white-space: nowrap; min-width: 220px;'>观测站 (Observatory)<hr><div style='text-align: left;'>🔸 感应器/视野 (Obs Speed/Sight)</div></div>"]:::upgrade

    Star["星门 (Stargate)<hr><div style='text-align: left;'>🟩 海盗船 (Corsair)<br>🟩 侦察机 (Scout)<br>🟩 航母 (Carrier) 🔒<br>🟩 仲裁者 (Arbiter) 🔒</div></div>"]:::producer
    Fleet["舰队航标 (Fleet Beacon)<hr><div style='text-align: left;'>🔸 航母载机量 (Carrier Cap)</div></div>"]:::upgrade
    Tribunal["<div style='white-space: nowrap; min-width: 220px;'>仲裁者法庭 (Arbiter Tribunal)<hr><div style='text-align: left;'>🔸 召回/静滞场 (Recall/Stasis)</div></div>"]:::upgrade

    %% 特殊独立单位
    Archons("<div style='white-space: nowrap; min-width: 220px;'>🔴 执政官(白球) / 黑暗执政官(红球)<br>Archon / Dark Archon</div>"):::mergeUnit

    %% ================= 建筑解锁关系 (粗实线: 向下发展) =================
    Nexus ==> Forge
    Nexus ==> Gateway
    Forge ==> Cannon
    Gateway ==> Battery
    Gateway ==> Cyber

    Cyber ==> Adun
    Adun ==> Archive
    Archive ==> Tribunal

    Cyber ==> Robo
    Robo ==> RoboBay
    Robo ==> Obs

    Cyber ==> Star
    Star ==> Fleet
    Star ==> Tribunal

    %% ================= 兵种合并关系 (细实线) =================
    Gateway -->|"圣堂合并 (Merge)"| Archons

    %% ================= 科技加成与影响连线 (虚线: 反馈加强与解锁) =================
    Forge -.->|"提地攻防 (Ground)"| Gateway
    Forge -.->|"提地攻防 (Ground)"| Robo

    Cyber -.->|"解锁龙骑(Unlock) & 加射程"| Gateway
    Cyber -.->|"提空攻防 (Air)"| Star

    Adun -.->|"提速 (Zealot)"| Gateway

    Archive -.->|"解锁圣堂(Unlock) & 法术"| Gateway
    Archive -.->|"解锁法术 (Spells)"| Archons

    RoboBay -.->|"解锁甲虫(Unlock) & 强化"| Robo
    Obs -.->|"解锁叮当(Unlock) & 强化"| Robo

    Fleet -.->|"解锁航母(Unlock) & 加载机量"| Star
    Tribunal -.->|"解锁仲裁(Unlock) & 法术"| Star
```

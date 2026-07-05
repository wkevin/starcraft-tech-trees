```mermaid
graph TD
    %% ================= 颜色与样式定义 =================
    classDef build fill:#1f77b4,color:white,stroke:#000,stroke-width:2px;
    classDef mergeUnit fill:#d62728,color:white,stroke:#000,stroke-width:2px,rx:15px,ry:15px;

    %% ================= 融合后的节点定义 =================
    Nexus["星灵枢纽 (Nexus)<hr>🟩 探机 (Probe)"]:::build
    Forge["锻造炉 (Forge)<hr>🔸 护盾/地防/地攻 (Shield/Armor/Weapon)"]:::build
    Cannon["光子炮台 (Photon Cannon)"]:::build
    Battery["护盾电池 (Shield Battery)"]:::build
    
    %% 兵种后增加 🔒 图标表示需要前置科技解锁
    Gateway["传送门 (Gateway)<hr>🟩 狂热者 (Zealot)<br>🟩 龙骑士 (Dragoon) 🔒<br>🟩 高阶圣堂 (High Templar) 🔒<br>🟩 暗影圣堂 (Dark Templar) 🔒"]:::build
    
    Cyber["控制核心 (Cyber Core)<hr>🔸 空军攻防 (Air W/A)<br>🔸 奇点充能 (Dragoon Range)"]:::build
    Adun["亚顿城塞 (Citadel of Adun)<hr>🔸 腿部强化 (Zealot Speed)"]:::build
    Archive["圣堂档案馆 (Templar Archives)<hr>🔸 幽能风暴/幻象 (Storm/Hallu)<br>🔸 精神控制/大漩涡 (MC/Maelstrom)"]:::build
    
    Robo["机械基地 (Robotics Facility)<hr>🟩 运输机 (Shuttle)<br>🟩 金甲虫 (Reaver) 🔒<br>🟩 观察者 (Observer) 🔒"]:::build
    RoboBay["机械支援湾 (Robo Support Bay)<hr>🔸 反重力驱动 (Shuttle Speed)<br>🔸 甲虫载弹/伤害 (Scarab Up)"]:::build
    Obs["观测站 (Observatory)<hr>🔸 感应器/视野 (Obs Speed/Sight)"]:::build
    
    Star["星门 (Stargate)<hr>🟩 海盗船 (Corsair)<br>🟩 侦察机 (Scout)<br>🟩 航母 (Carrier) 🔒<br>🟩 仲裁者 (Arbiter) 🔒"]:::build
    Fleet["舰队航标 (Fleet Beacon)<hr>🔸 航母载机量 (Carrier Cap)"]:::build
    Tribunal["仲裁者法庭 (Arbiter Tribunal)<hr>🔸 召回/静滞场 (Recall/Stasis)"]:::build

    %% 特殊独立单位
    Archons("🔴 执政官(白球) / 黑暗执政官(红球)<br>Archon / Dark Archon"):::mergeUnit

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
    
    %% 解锁关系通过向上反馈的虚线完美表达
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

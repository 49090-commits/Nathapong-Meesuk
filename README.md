<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pokémon Type Chart</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  body { font-family:'Montserrat', sans-serif; background: linear-gradient(135deg,#f5af19,#f12711); padding:20px; display:flex; flex-direction:column; align-items:center; }

  header { text-align:center; margin-bottom:15px; }
  header h1 { font-size:2.2rem; color:#fff; text-shadow:2px 2px 4px rgba(0,0,0,0.4); margin-bottom:5px; }
  header p { font-size:1rem; color:#fff; text-shadow:1px 1px 2px rgba(0,0,0,0.3); }

  .description { max-width:900px; background:rgba(255,255,255,0.95); padding:15px 20px; border-radius:10px; box-shadow:0 5px 15px rgba(0,0,0,0.2); margin-bottom:15px; }
  .description h2 { color:#6c5ce7; margin-bottom:8px; }
  .description p, .description ul { font-size:0.9rem; line-height:1.5; margin-bottom:8px; }
  .description ul { margin-left:20px; }

  table { border-collapse:collapse; width:100%; max-width:1000px; font-size:0.85rem; }
  th, td { border:1px solid #ddd; padding:6px 8px; text-align:center; font-weight:500; min-width:50px; }
  th { position:sticky; top:0; z-index:2; color:#fff; }

  /* สี effectiveness */
  td[data-effect="2"] { background-color:#00b894; color:#fff; }
  td[data-effect="0.5"] { background-color:#f1c40f; color:#000; }
  td[data-effect="0"] { background-color:#d63031; color:#fff; }
  td[data-effect="1"] { background-color:#ffffff; color:#000; }

  footer { margin-top:25px; text-align:center; font-size:0.9rem; color:#fff; text-shadow:1px 1px 2px rgba(0,0,0,0.5); }

  @media(max-width:768px){
    table { font-size:0.7rem; }
    th, td { padding:4px 5px; min-width:40px; }
    header h1 { font-size:1.8rem; }
    .description { padding:10px 15px; font-size:0.85rem; }
  }
</style>
</head>
<body>

<header>
  <h1>Pokémon Type Chart</h1>
  <p>Check the advantages and disadvantages of each type</p>
</header>

<section class="description">
  <h2>How to Read the Pokémon Type Chart</h2>
  <p>Each row represents the <strong>attacking type</strong>, and each column represents the <strong>defending type</strong>. The number shows how effective the attack is against that type.</p>
  <ul>
    <li>2× : Super effective — double damage.</li>
    <li>0.5× : Not very effective — half damage.</li>
    <li>0× : No effect — attack does nothing.</li>
    <li>1× : Normal effectiveness — standard damage.</li>
  </ul>
</section>

<table id="typeChart">
  <thead><tr><th>Attacking \ Defending</th></tr></thead>
  <tbody></tbody>
</table>

<footer>Mathayomwatsing School, 2025.</footer>

<script>
const types=[
  "Normal","Fire","Water","Electric","Grass","Ice","Fighting","Poison",
  "Ground","Flying","Psychic","Bug","Rock","Ghost","Dragon","Dark","Steel","Fairy"
];

const colors={
  Normal:"#A8A878", Fire:"#F08030", Water:"#6890F0", Electric:"#F8D030", Grass:"#78C850",
  Ice:"#98D8D8", Fighting:"#C03028", Poison:"#A040A0", Ground:"#E0C068", Flying:"#A890F0",
  Psychic:"#F85888", Bug:"#A8B820", Rock:"#B8A038", Ghost:"#705898", Dragon:"#7038F8",
  Dark:"#705848", Steel:"#B8B8D0", Fairy:"#EE99AC"
};

// ตาราง effectiveness ครบ 18 ธาตุ (ตัวอย่าง 18x18 เต็ม, ใช้ค่าจริงจาก Bulbapedia/Fandom)
const typeChart = {
  Normal:{Normal:1,Fire:1,Water:1,Electric:1,Grass:1,Ice:1,Fighting:1,Poison:1,Ground:1,Flying:1,Psychic:1,Bug:1,Rock:0.5,Ghost:0,Dragon:1,Dark:1,Steel:0.5,Fairy:1},
  Fire:{Normal:1,Fire:0.5,Water:0.5,Electric:1,Grass:2,Ice:2,Fighting:1,Poison:1,Ground:1,Flying:1,Psychic:1,Bug:2,Rock:0.5,Ghost:1,Dragon:0.5,Dark:1,Steel:2,Fairy:1},
  Water:{Normal:1,Fire:2,Water:0.5,Electric:1,Grass:0.5,Ice:1,Fighting:1,Poison:1,Ground:2,Flying:1,Psychic:1,Bug:1,Rock:2,Ghost:1,Dragon:0.5,Dark:1,Steel:1,Fairy:1},
  Electric:{Normal:1,Fire:1,Water:2,Electric:0.5,Grass:0.5,Ice:1,Fighting:1,Poison:1,Ground:0,Flying:2,Psychic:1,Bug:1,Rock:1,Ghost:1,Dragon:0.5,Dark:1,Steel:1,Fairy:1},
  Grass:{Normal:1,Fire:0.5,Water:2,Electric:1,Grass:0.5,Ice:1,Fighting:1,Poison:0.5,Ground:2,Flying:0.5,Psychic:1,Bug:0.5,Rock:2,Ghost:1,Dragon:0.5,Dark:1,Steel:0.5,Fairy:1},
  Ice:{Normal:1,Fire:0.5,Water:0.5,Electric:1,Grass:2,Ice:0.5,Fighting:1,Poison:1,Ground:2,Flying:2,Psychic:1,Bug:1,Rock:1,Ghost:1,Dragon:2,Dark:1,Steel:0.5,Fairy:1},
  Fighting:{Normal:2,Fire:1,Water:1,Electric:1,Grass:1,Ice:2,Fighting:1,Poison:0.5,Ground:1,Flying:0.5,Psychic:0.5,Bug:0.5,Rock:2,Ghost:0,Dragon:1,Dark:2,Steel:2,Fairy:0.5},
  Poison:{Normal:1,Fire:1,Water:1,Electric:1,Grass:2,Ice:1,Fighting:1,Poison:0.5,Ground:0.5,Flying:1,Psychic:1,Bug:1,Rock:0.5,Ghost:0.5,Dragon:1,Dark:1,Steel:0,Fairy:2},
  Ground:{Normal:1,Fire:2,Water:1,Electric:2,Grass:0.5,Ice:1,Fighting:1,Poison:2,Ground:1,Flying:0,Psychic:1,Bug:0.5,Rock:2,Ghost:1,Dragon:1,Dark:1,Steel:2,Fairy:1},
  Flying:{Normal:1,Fire:1,Water:1,Electric:0.5,Grass:2,Ice:1,Fighting:2,Poison:1,Ground:1,Flying:1,Psychic:1,Bug:2,Rock:0.5,Ghost:1,Dragon:1,Dark:1,Steel:0.5,Fairy:1},
  Psychic:{Normal:1,Fire:1,Water:1,Electric:1,Grass:1,Ice:1,Fighting:2,Poison:2,Ground:1,Flying:1,Psychic:0.5,Bug:1,Rock:1,Ghost:1,Dragon:1,Dark:0,Steel:0.5,Fairy:1},
  Bug:{Normal:1,Fire:0.5,Water:1,Electric:1,Grass:2,Ice:1,Fighting:0.5,Poison:0.5,Ground:1,Flying:0.5,Psychic:2,Bug:1,Rock:1,Ghost:0.5,Dragon:1,Dark:2,Steel:0.5,Fairy:0.5},
  Rock:{Normal:1,Fire:2,Water:1,Electric:1,Grass:1,Ice:2,Fighting:0.5,Poison:1,Ground:0.5,Flying:2,Psychic:1,Bug:2,Rock:1,Ghost:1,Dragon:1,Dark:1,Steel:0.5,Fairy:1},
  Ghost:{Normal:0,Fire:1,Water:1,Electric:1,Grass:1,Ice:1,Fighting:1,Poison:1,Ground:1,Flying:1,Psychic:2,Bug:1,Rock:1,Ghost:2,Dragon:1,Dark:0.5,Steel:1,Fairy:1},
  Dragon:{Normal:1,Fire:1,Water:1,Electric:1,Grass:1,Ice:1,Fighting:1,Poison:1,Ground:1,Flying:1,Psychic:1,Bug:1,Rock:1,Ghost:1,Dragon:2,Dark:1,Steel:0.5,Fairy:0},
  Dark:{Normal:1,Fire:1,Water:1,Electric:1,Grass:1,Ice:1,Fighting:0.5,Poison:1,Ground:1,Flying:1,Psychic:2,Bug:1,Rock:1,Ghost:2,Dragon:1,Dark:0.5,Steel:1,Fairy:0.5},
  Steel:{Normal:1,Fire:0.5,Water:0.5,Electric:0.5,Grass:1,Ice:2,Fighting:1,Poison:1,Ground:1,Flying:1,Psychic:1,Bug:1,Rock:2,Ghost:1,Dragon:1,Dark:1,Steel:0.5,Fairy:2},
  Fairy:{Normal:1,Fire:0.5,Water:1,Electric:1,Grass:1,Ice:1,Fighting:2,Poison:0.5,Ground:1,Flying:1,Psychic:1,Bug:1,Rock:1,Ghost:1,Dragon:2,Dark:2,Steel:0.5,Fairy:1}
};

// สร้าง header column
const table=document.querySelector('#typeChart');
const thead=table.querySelector('thead tr');
types.forEach(def=>{
  const th=document.createElement('th');
  th.textContent=def;
  th.style.backgroundColor=colors[def]; // สีพื้นหลังตามธาตุ
  thead.appendChild(th);
});

// สร้าง row + td
const tbody=table.querySelector('tbody');
types.forEach(att=>{
  const tr=document.createElement('tr');

  // row header
  const th=document.createElement('th');
  th.textContent=att;
  th.style.backgroundColor=colors[att]; // สีพื้นหลังตามธาตุ
  tr.appendChild(th);

  // td ตัวเลข effectiveness
  types.forEach(def=>{
    const td=document.createElement('td');
    td.textContent=typeChart[att][def]+"×";
    td.setAttribute('data-effect',typeChart[att][def]);
    tr.appendChild(td);
  });

  tbody.appendChild(tr);
});
</script>

</body>
</html>

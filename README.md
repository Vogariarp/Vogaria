<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Vogaria Whitelists</title>
<style>
  :root{
    --bg:#1c1c1c; --panel:#222; --accent:#00aaff; --muted:#ccc;
  }
  body{font-family:Arial, sans-serif;margin:0;background:var(--bg);color:#fff}
  header{text-align:center;padding:40px 16px;background:#111}
  h1{color:var(--accent);margin:0 0 8px}
  p{color:var(--muted);margin:0}
  .jobs{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;padding:20px}
  .job-btn{background:var(--accent);color:#fff;padding:10px 18px;border:0;border-radius:8px;cursor:pointer}
  .form-section{max-width:660px;margin:20px auto;padding:18px;border-radius:10px;background:var(--panel);display:none}
  .form-section.active{display:block}
  label{display:block;margin-top:10px;color:var(--muted);font-size:14px}
  input,textarea,select{width:100%;padding:10px;margin-top:6px;border-radius:6px;border:0;background:#111;color:#fff}
  .actions{margin-top:12px;display:flex;gap:8px}
  .primary{background:var(--accent);border:0;color:#fff;padding:10px 14px;border-radius:6px;cursor:pointer}
  .secondary{background:#333;border:0;color:#ddd;padding:10px 14px;border-radius:6px;cursor:pointer}
  .notice{margin-top:10px;color:#bfefff}
  footer{text-align:center;padding:14px;background:#111;color:#888;margin-top:28px}
  @media(max-width:520px){.jobs{padding:12px}.form-section{margin:12px}}
</style>
</head>
<body>

<header>
  <h1>Vogaria Whitelists</h1>
  <p>Rejoignez l'élite de Vogaria. Postulez pour les postes à responsabilité.</p>
</header>

<section class="jobs" role="navigation" aria-label="Postes disponibles">
  <button class="job-btn" data-job="gerant_sp">Gérant Sapeur Pompier</button>
  <button class="job-btn" data-job="gerant_police">Gérant Police</button>
  <button class="job-btn" data-job="gerant_ems">Gérant EMS</button>
  <button class="job-btn" data-job="gerant_dir">Gérant D.I.R.</button>
  <button class="job-btn" data-job="gerant_justice">Gérant Justice</button>
  <button class="job-btn" data-job="gerant_gendarme">Gérant Gendarme</button>
</section>

<section class="form-section" id="form-section" aria-live="polite">
  <h2 id="form-title">Candidature</h2>
  <form id="app-form" novalidate>
    <label for="nom">Nom RP complet</label>
    <input id="nom" name="nom" type="text" required />

    <label for="pseudo">Pseudo Roblox</label>
    <input id="pseudo" name="pseudo" type="text" required />

    <label for="discord">Identifiant Discord</label>
    <input id="discord" name="discord" type="text" required />

    <label for="age">Âge RP</label>
    <input id="age" name="age" type="number" min="0" required />

    <label for="experience">Expérience sur Vogaria / ERLC</label>
    <textarea id="experience" name="experience" rows="4" required></textarea>

    <label for="motivation">Pourquoi ce poste ?</label>
    <textarea id="motivation" name="motivation" rows="4" required></textarea>

    <label for="dispo">Disponibilités</label>
    <input id="dispo" name="dispo" type="text" required />

    <label for="ancienposte">Poste précédent (si applicable)</label>
    <textarea id="ancienposte" name="ancienposte" rows="2"></textarea>

    <label><input id="confirmation" name="confirmation" type="checkbox" required /> Je confirme mes informations</label>

    <div class="actions">
      <button type="submit" class="primary">Envoyer la candidature</button>
      <button type="button" class="secondary" id="cancel-btn">Annuler</button>
    </div>

    <div id="status" class="notice" role="status" aria-live="polite"></div>
  </form>
</section>

<footer>&copy; 2025 Vogaria | Tous droits réservés</footer>

<script>
  // Discord Webhook URL
  const webhookURL = "https://discord.com/api/webhooks/1434096325460230155/S5ZtuB_ZFXCRdjiHIf6onjRdMm3eS_IRXc8fT30NhHgZKM1gu9tZT8-VsXesb_23-GMy";

  const jobButtons = document.querySelectorAll('.job-btn');
  const formSection = document.getElementById('form-section');
  const form = document.getElementById('app-form');
  const title = document.getElementById('form-title');
  const status = document.getElementById('status');
  const cancelBtn = document.getElementById('cancel-btn');
  let currentJob = null;

  jobButtons.forEach(btn => {
    btn.addEventListener('click', () => {
      currentJob = btn.dataset.job;
      title.textContent = `Candidature - ${btn.innerText}`;
      formSection.classList.add('active');
      window.scrollTo({ top: formSection.offsetTop - 20, behavior: 'smooth' });
    });
  });

  cancelBtn.addEventListener('click', () => {
    form.reset();
    formSection.classList.remove('active');
    status.textContent = '';
  });

  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    status.textContent = 'Envoi en cours…';

    const data = Object.fromEntries(new FormData(form).entries());
    data.role = currentJob || 'inconnu';

    const discordPayload = {
      content: null,
      embeds: [{
        title: `Nouvelle candidature : ${currentJob || 'inconnu'}`,
        color: 3447003,
        fields: Object.entries(data).map(([name,value])=>({name,value:inline:false}))
      }]
    };

    try {
      const res = await fetch(webhookURL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(discordPayload)
      });
      if (!res.ok) throw new Error('Erreur lors de l’envoi');
      status.textContent = 'Candidature envoyée !';
      form.reset();
      setTimeout(()=> formSection.classList.remove('active'), 1400);
    } catch(err) {
      console.error(err);
      status.textContent = 'Erreur lors de l’envoi — réessaie plus tard.';
    }
  });
</script>

</body>
</html>

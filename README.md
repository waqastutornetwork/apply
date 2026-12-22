<!DOCTYPE html>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Apply - Waqas Tutor Network</title>
<p><a id="go">Tap here to open WhatsApp</a></p>
<script>
const id = new URLSearchParams(location.search).get("r") || "";
const msg = [
  "I would like to apply for the following tuition.",
  "*Request ID:* " + id,
  "*My Tutor ID:* ",
  "*Available for a demo class (Yes/No):* "
].join("\n");
const url = "https://wa.me/923175063243?text=" + encodeURIComponent(msg);
document.getElementById("go").href = url;
location.replace(url);
</script>

# Brief: Doura, a booking app for beauty salons

Read AGENT_BRIEF.md first. Its tools, rules, budget and final report all apply.

Doura is a web app (a PWA) that nail, hair and brow salons in Brazil use. The salon
owner (the "dona") runs her agenda on her phone, and clients book through a public
link (`/s/<apelido>`). The whole interface is in Brazilian Portuguese only. Do not
report missing translations to your language. Do report Portuguese text that is cut,
overflows or is confusing.

The site opens on the sign-up page. Play your persona as a salon owner trying the
app for the first time. Then switch roles and book as one of her clients.

1. **Sign up as the owner.**
   - Name: `Teste <persona>`.
   - E-mail: `success+<persona>@simulator.amazonses.com`.
   - Password: invent one of 12+ characters.
   - Salon name: `Studio Teste <persona>`.
   - WhatsApp: `11 91234-5678`.
   - Link name (apelido): `teste-<persona>`.
   - The app shows a recovery code once. Note that you saw it and continue.
2. **First access, three steps.**
   - Change the price of one service.
   - Look at the working hours.
   - Reach the screen with your booking link.
3. **Book as a client.**
   - Open your own public link, the address shown in step 2. With `reload`/the
     address bar unavailable, use the link on the page.
   - Pick a service, a day and a time, and confirm.
   - Client name: `Cliente Teste`. WhatsApp: `11 98765-4321`.
4. **Back as the owner.**
   - Go to `/app`, find the new booking in the agenda and open it.
   - Mark it as done ("Concluir atendimento") with a different amount.
5. **Anything left in your budget:** explore the other tabs (Clientes, Caixa, Mais).
   - Never press "Convidar profissional", and never delete anything.
   - Links to WhatsApp are blocked here. Only note where they would go.

Severity guide: anything that stops the owner from signing up or a client from
booking is a blocker. Layout and accessibility problems on your device are major
when they hide a control, and minor otherwise.

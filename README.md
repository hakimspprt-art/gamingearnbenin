# gamingearnbeninimport { useState } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button";

/* GAMING EARN BÉNIN - PRO VERSION (Frontend + Backend ready structure) Backend recommandé : Supabase / Firebase */

export default function GamingEarnBeninPRO() { const [page, setPage] = useState("home"); const [user, setUser] = useState(null); const [isAdmin] = useState(false);

const [form, setForm] = useState({ email: "", password: "", name: "" });

// SIMULATION AUTH (à remplacer par Supabase Auth) const authLogin = () => { if (form.email && form.password) { const fakeUser = { id: Date.now(), name: form.name || "Player", email: form.email, points: 350, balance: 5000, level: "Pro Gamer", }; setUser(fakeUser); setPage("dashboard"); } };

const logout = () => { setUser(null); setPage("home"); };

const withdraw = () => { alert("Demande de retrait envoyée (MTN / Moov Mobile Money - simulation)"); };

const addPoints = () => { setUser({ ...user, points: user.points + 50, balance: user.balance + 200, }); };

return ( <div className="min-h-screen bg-gradient-to-b from-black to-green-900 text-white p-6">

{/* HEADER */}
  <header className="flex justify-between items-center mb-6">
    <h1 className="text-xl font-bold">Gaming Earn Bénin PRO</h1>
    <div className="flex gap-2">
      {!user ? (
        <Button onClick={() => setPage("login")} className="bg-green-500">
          Connexion
        </Button>
      ) : (
        <Button onClick={logout} className="bg-red-500">
          Déconnexion
        </Button>
      )}
    </div>
  </header>

  {/* HOME */}
  {page === "home" && (
    <div className="text-center">
      <h2 className="text-4xl font-bold mb-4">Gaming Earn Bénin PRO 🎮</h2>
      <p className="text-gray-300 mb-6">
        Gagne de l’argent via missions, tournois et récompenses gaming.
      </p>
      <Button className="bg-green-500" onClick={() => setPage("login")}>
        Rejoindre maintenant
      </Button>
    </div>
  )}

  {/* LOGIN */}
  {page === "login" && (
    <Card className="max-w-md mx-auto bg-black/40">
      <CardContent className="p-6">
        <h2 className="text-xl mb-4">Créer un compte / Connexion</h2>

        <input
          placeholder="Nom"
          className="w-full p-2 mb-2 text-black"
          onChange={(e) => setForm({ ...form, name: e.target.value })}
        />

        <input
          placeholder="Email"
          className="w-full p-2 mb-2 text-black"
          onChange={(e) => setForm({ ...form, email: e.target.value })}
        />

        <input
          placeholder="Mot de passe"
          type="password"
          className="w-full p-2 mb-4 text-black"
          onChange={(e) => setForm({ ...form, password: e.target.value })}
        />

        <Button className="bg-green-500 w-full" onClick={authLogin}>
          Entrer
        </Button>
      </CardContent>
    </Card>
  )}

  {/* DASHBOARD */}
  {page === "dashboard" && user && (
    <div>
      <h2 className="text-2xl mb-4">Bienvenue {user.name} 🔥</h2>

      <div className="grid md:grid-cols-3 gap-4 mb-6">
        <Card className="bg-black/40"><CardContent className="p-4">Points: {user.points}</CardContent></Card>
        <Card className="bg-black/40"><CardContent className="p-4">Solde: {user.balance} FCFA</CardContent></Card>
        <Card className="bg-black/40"><CardContent className="p-4">Niveau: {user.level}</CardContent></Card>
      </div>

      <div className="flex gap-2 flex-wrap">
        <Button className="bg-blue-500" onClick={addPoints}>
          Jouer & gagner
        </Button>

        <Button className="bg-yellow-500">
          Missions
        </Button>

        <Button className="bg-green-500" onClick={withdraw}>
          Retrait Mobile Money
        </Button>
      </div>

      {/* ADMIN PANEL */}
      {isAdmin && (
        <div className="mt-8 p-4 border border-green-500">
          <h3 className="text-lg mb-2">Admin Panel</h3>
          <p>Gestion utilisateurs, paiements, stats (à connecter backend)</p>
        </div>
      )}
    </div>
  )}
</div>

); }

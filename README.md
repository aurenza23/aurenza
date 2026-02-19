# aurenzaimport { useState } from "react";
import { motion } from "framer-motion";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";

export default function AurenzaTravel() {
  const [selectedCategory, setSelectedCategory] = useState("Todos");
  const [selectedRegion, setSelectedRegion] = useState("Todas");
  const [formData, setFormData] = useState({ name: "", email: "", message: "" });
  const [submitted, setSubmitted] = useState(false);

  const destinations = [
    { name: "Maldivas", category: "Playa", region: "Asia" },
    { name: "Cancún", category: "Playa", region: "América" },
    { name: "París", category: "Ciudad", region: "Europa" },
    { name: "Roma", category: "Ciudad", region: "Europa" },
    { name: "Patagonia", category: "Aventura", region: "América" },
    { name: "Islandia", category: "Aventura", region: "Europa" },
  ];

  const filtered = destinations.filter((d) =>
    (selectedCategory === "Todos" || d.category === selectedCategory) &&
    (selectedRegion === "Todas" || d.region === selectedRegion)
  );

  const handleSubmit = (e) => {
    e.preventDefault();
    setSubmitted(true);
  };

  return (
    <div className="min-h-screen bg-neutral-50 text-neutral-800">
      {/* Hero */}
      <section className="h-[85vh] flex flex-col justify-center items-center text-center px-6 bg-gradient-to-br from-amber-200 via-neutral-100 to-amber-50">
        <motion.h1
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.6 }}
          className="text-5xl md:text-6xl font-semibold mb-6"
        >
          Aurenza Travel
        </motion.h1>
        <p className="text-lg md:text-xl mb-8 max-w-2xl">
          Descubrí el mundo con experiencias diseñadas a tu medida.
        </p>
        <div className="flex gap-4">
          <Button className="rounded-2xl px-8 py-6 text-lg shadow-lg">
            Explorar
          </Button>
          <Button variant="outline" className="rounded-2xl px-8 py-6 text-lg">
            Contacto
          </Button>
        </div>
      </section>

      {/* Services Subdivisions */}
      <section className="py-20 px-6 bg-white">
        <h2 className="text-3xl font-semibold text-center mb-12">Nuestros Servicios</h2>
        <div className="grid md:grid-cols-4 gap-6 max-w-6xl mx-auto">
          {["Vuelos", "Hoteles", "Experiencias", "Asistencia 24/7"].map((service, i) => (
            <Card key={i} className="rounded-2xl shadow-md hover:shadow-xl transition">
              <CardContent className="p-6 text-center">
                <h3 className="text-lg font-semibold">{service}</h3>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* Filters */}
      <section className="py-20 px-6 max-w-6xl mx-auto">
        <h2 className="text-3xl font-semibold text-center mb-10">Explorá destinos</h2>

        <div className="flex flex-wrap justify-center gap-4 mb-6">
          {["Todos", "Playa", "Ciudad", "Aventura"].map((cat) => (
            <Button
              key={cat}
              variant={selectedCategory === cat ? "default" : "outline"}
              onClick={() => setSelectedCategory(cat)}
              className="rounded-2xl"
            >
              {cat}
            </Button>
          ))}
        </div>

        <div className="flex flex-wrap justify-center gap-4 mb-10">
          {["Todas", "Europa", "América", "Asia"].map((reg) => (
            <Button
              key={reg}
              variant={selectedRegion === reg ? "default" : "outline"}
              onClick={() => setSelectedRegion(reg)}
              className="rounded-2xl"
            >
              {reg}
            </Button>
          ))}
        </div>

        <div className="grid md:grid-cols-3 gap-6">
          {filtered.map((dest, index) => (
            <motion.div
              key={index}
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ duration: 0.4 }}
            >
              <Card className="rounded-2xl shadow-md hover:shadow-xl transition">
                <CardContent className="p-6">
                  <h3 className="text-xl font-semibold mb-2">{dest.name}</h3>
                  <p className="text-neutral-600">
                    {dest.category} · {dest.region}
                  </p>
                </CardContent>
              </Card>
            </motion.div>
          ))}
        </div>
      </section>

      {/* Contact Section */}
      <section className="py-20 px-6 bg-neutral-100">
        <div className="max-w-xl mx-auto">
          <h2 className="text-3xl font-semibold text-center mb-8">Contacto</h2>

          {submitted ? (
            <motion.div
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              className="text-center bg-white p-8 rounded-2xl shadow-md"
            >
              <h3 className="text-xl font-semibold mb-4">¡Mensaje enviado!</h3>
              <p>Te responderemos a la brevedad.</p>
            </motion.div>
          ) : (
            <form
              onSubmit={handleSubmit}
              className="bg-white p-8 rounded-2xl shadow-md space-y-6"
            >
              <Input
                placeholder="Tu nombre"
                value={formData.name}
                onChange={(e) => setFormData({ ...formData, name: e.target.value })}
                required
              />
              <Input
                type="email"
                placeholder="Tu email"
                value={formData.email}
                onChange={(e) => setFormData({ ...formData, email: e.target.value })}
                required
              />
              <Textarea
                placeholder="Contanos qué viaje estás buscando"
                value={formData.message}
                onChange={(e) => setFormData({ ...formData, message: e.target.value })}
                required
              />
              <Button type="submit" className="w-full rounded-2xl text-lg">
                Enviar mensaje
              </Button>
            </form>
          )}
        </div>
      </section>

      {/* Footer */}
      <footer className="py-8 text-center text-neutral-500 text-sm">
        © {new Date().getFullYear()} Aurenza Travel. Todos los derechos reservados.
      </footer>
    </div>
  );
}

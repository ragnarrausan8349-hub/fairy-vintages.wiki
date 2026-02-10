Welcome to the fairy-vintages wiki!
import React from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { ShoppingCart, MessageCircle } from "lucide-react";

export default function EcommerceSite() {
  return (
    <div className="min-h-screen bg-gray-50">
      {/* Header */}
      <header className="bg-white shadow-md sticky top-0 z-50">
        <div className="max-w-7xl mx-auto flex justify-between items-center p-4">
          <h1 className="text-2xl font-bold">Your Brand Logo</h1>
          <nav className="space-x-4">
            <a href="#home">Home</a>
            <a href="#products">Products</a>
            <a href="#new">New</a>
            <a href="#book">Book Now</a>
          </nav>
        </div>
      </header>

      {/* Hero */}
      <section id="home" className="text-center py-20 bg-gradient-to-r from-indigo-500 to-purple-600 text-white">
        <h2 className="text-4xl font-bold mb-4">আপনার পছন্দের প্রোডাক্ট এক জায়গায়</h2>
        <p className="mb-6">AI recommendation সহ স্মার্ট অনলাইন শপ</p>
        <Button size="lg">Shop Now</Button>
      </section>

      {/* Products */}
      <section id="products" className="max-w-7xl mx-auto py-16 grid grid-cols-1 md:grid-cols-3 gap-6">
        {[1,2,3].map(i => (
          <Card key={i} className="rounded-2xl shadow-lg">
            <CardContent className="p-4">
              <img src="https://via.placeholder.com/300" className="rounded-xl mb-4" />
              <h3 className="text-xl font-semibold">Product {i}</h3>
              <p className="text-gray-600">৳ Price</p>
              <Button className="mt-4 w-full"><ShoppingCart className="mr-2"/>Buy Now</Button>
            </CardContent>
          </Card>
        ))}
      </section>

      {/* WhatsApp Button */}
      <a href="https://wa.me/8801XXXXXXXXX" className="fixed bottom-6 right-6 bg-green-500 text-white p-4 rounded-full shadow-lg">
        <MessageCircle />
      </a>

      {/* Footer */}
      <footer className="bg-gray-900 text-white text-center py-6">
        <p>© 2026 Your Brand. All rights reserved.</p>
        <p>bKash | Nagad Supported</p>
      </footer>
    </div>
  );
}

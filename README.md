# Charz-Laundry-
export default function CharzLaundryWebsite() { return ( <div className="min-h-screen bg-[#060b3d] text-white font-sans"> {/* Hero Section */} <section className="relative overflow-hidden px-6 py-16 md:px-20"> <div className="absolute top-10 right-10 w-40 h-40 bg-purple-500/20 rounded-full blur-3xl"></div> <div className="absolute bottom-0 left-0 w-52 h-52 bg-indigo-500/20 rounded-full blur-3xl"></div>

<div className="grid md:grid-cols-2 gap-10 items-center relative z-10">
      <div>
        <div className="inline-block px-4 py-2 rounded-full bg-purple-500/20 border border-purple-400 text-sm tracking-wide mb-6">
          CLEAN • FRESH • FAST
        </div>

        <h1 className="text-5xl md:text-7xl font-black leading-tight mb-6">
          CHARZ
          <span className="block text-purple-400">LAUNDRY EXPRESS</span>
        </h1>

        <p className="text-lg text-gray-300 leading-relaxed mb-8 max-w-xl">
          Premium laundry solutions in Cotswold Hills, Malbereign. Fast, affordable and reliable laundry services for individuals, families, and businesses.
        </p>

        <div className="flex flex-wrap gap-4">
          <button className="bg-purple-500 hover:bg-purple-600 transition px-8 py-4 rounded-2xl text-lg font-semibold shadow-2xl shadow-purple-500/30">
            Book a Service
          </button>

          <button className="border border-purple-400 hover:bg-purple-500/10 transition px-8 py-4 rounded-2xl text-lg font-semibold">
            View Pricing
          </button>
        </div>
      </div>

      <div className="relative flex justify-center">
        <div className="bg-gradient-to-br from-purple-500/30 to-indigo-500/20 p-8 rounded-[2rem] border border-purple-400/20 shadow-2xl backdrop-blur-sm">
          <img
            src="/mnt/data/156315.jpg"
            alt="Charz Laundry Logo"
            className="w-full max-w-md rounded-3xl"
          />
        </div>
      </div>
    </div>
  </section>

  {/* Services Section */}
  <section className="px-6 md:px-20 py-16">
    <div className="text-center mb-14">
      <h2 className="text-4xl md:text-5xl font-black mb-4">
        OUR SERVICES
      </h2>
      <p className="text-gray-300 text-lg">
        Affordable laundry packages tailored for your needs.
      </p>
    </div>

    <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
      {[
        {
          title: 'Wash Only',
          price: '$2',
          detail: 'Per KG',
        },
        {
          title: 'Wash & Dry',
          price: '$4',
          detail: 'Per KG',
        },
        {
          title: 'Wash, Dry & Fold',
          price: '$7',
          detail: 'Per KG',
        },
        {
          title: 'Blankets & Duvets',
          price: '$5',
          detail: 'Per KG or Per Item',
        },
      ].map((service, index) => (
        <div
          key={index}
          className="bg-white/5 border border-purple-400/20 rounded-[2rem] p-8 hover:scale-105 transition duration-300 shadow-xl"
        >
          <div className="w-16 h-16 rounded-2xl bg-purple-500/20 flex items-center justify-center text-3xl mb-6">
            🧺
          </div>

          <h3 className="text-2xl font-bold mb-3">{service.title}</h3>
          <p className="text-5xl font-black text-purple-400 mb-3">
            {service.price}
          </p>
          <p className="text-gray-300 uppercase tracking-wider">
            {service.detail}
          </p>
        </div>
      ))}
    </div>
  </section>

  {/* Express Section */}
  <section className="px-6 md:px-20 py-10">
    <div className="bg-gradient-to-r from-purple-600 to-indigo-700 rounded-[2rem] p-10 flex flex-col md:flex-row justify-between items-center gap-6 shadow-2xl">
      <div>
        <h2 className="text-4xl font-black mb-2">⚡ EXPRESS SERVICE</h2>
        <p className="text-lg text-gray-100">
          Need your laundry done faster? Upgrade to our express service.
        </p>
      </div>

      <div className="text-center">
        <div className="text-6xl font-black">+$1</div>
        <div className="uppercase tracking-widest text-sm mt-2">
          Faster Turnaround
        </div>
      </div>
    </div>
  </section>

  {/* VIP Tracking Section */}
  <section className="px-6 md:px-20 py-16">
    <div className="text-center mb-14">
      <h2 className="text-4xl md:text-5xl font-black mb-4 text-purple-400">
        VIP LAUNDRY TRACKING
      </h2>
      <p className="text-gray-300 text-lg max-w-3xl mx-auto">
        Our VIP customers can track the real-time progress of their laundry directly from the website.
        From washing to drying and ready-for-pickup notifications, you stay updated every step of the way.
      </p>
    </div>

    <div className="grid lg:grid-cols-2 gap-8 items-center">
      <div className="bg-white/5 border border-purple-400/20 rounded-[2rem] p-8 shadow-2xl">
        <div className="flex items-center justify-between mb-6">
          <h3 className="text-3xl font-bold">Current Laundry Status</h3>
          <span className="bg-purple-500 px-4 py-2 rounded-full text-sm font-bold">
            VIP ACCESS
          </span>
        </div>

        <div className="space-y-6">
          {[
            { stage: 'Order Received', progress: '100%' },
            { stage: 'Washing', progress: '100%' },
            { stage: 'Drying', progress: '80%' },
            { stage: 'Folding & Packaging', progress: '45%' },
            { stage: 'Ready for Pickup', progress: 'Pending' },
          ].map((item, index) => (
            <div key={index}>
              <div className="flex justify-between mb-2 text-sm uppercase tracking-wider">
                <span>{item.stage}</span>
                <span className="text-purple-300">{item.progress}</span>
              </div>

              <div className="w-full bg-white/10 rounded-full h-4 overflow-hidden">
                <div
                  className="bg-gradient-to-r from-purple-400 to-indigo-400 h-4 rounded-full"
                  style={{
                    width:
                      item.progress === 'Pending'
                        ? '10%'
                        : item.progress,
                  }}
                ></div>
              </div>
            </div>
          ))}
        </div>
      </div>

      <div className="bg-gradient-to-br from-purple-600/20 to-indigo-700/20 border border-purple-400/20 rounded-[2rem] p-10 shadow-xl">
        <div className="text-6xl mb-6">⭐</div>

        <h3 className="text-4xl font-black mb-6">
          Become a VIP Customer
        </h3>

        <p className="text-lg text-gray-300 leading-relaxed mb-6">
          Customers become eligible to apply for VIP membership after using our laundry services more than five times.
        </p>

        <ul className="space-y-4 text-gray-200 text-lg">
          <li>✔ Real-time laundry progress tracking</li>
          <li>✔ Priority handling & express support</li>
          <li>✔ Faster turnaround times</li>
          <li>✔ Exclusive promotions & discounts</li>
          <li>✔ Personalized customer support</li>
        </ul>

        <button className="mt-8 bg-purple-500 hover:bg-purple-600 transition px-8 py-4 rounded-2xl font-bold text-lg shadow-lg shadow-purple-500/30">
          Apply for VIP Membership
        </button>
      </div>
    </div>
  </section>

  {/* Why Choose Us */}
  <section className="px-6 md:px-20 py-16">
    <div className="grid md:grid-cols-3 gap-6">
      {[
        'Professional Quality Cleaning',
        'Affordable Pricing',
        'Fast & Reliable Service',
      ].map((item, index) => (
        <div
          key={index}
          className="bg-white/5 border border-white/10 rounded-[2rem] p-8 text-center"
        >
          <div className="text-5xl mb-4">✨</div>
          <h3 className="text-2xl font-bold">{item}</h3>
        </div>
      ))}
    </div>
  </section>

  {/* Contact Section */}}
  <section className="px-6 md:px-20 py-16">
    <div className="bg-white/5 border border-purple-400/20 rounded-[2rem] p-10 grid md:grid-cols-2 gap-10">
      <div>
        <h2 className="text-4xl font-black mb-6">CONTACT US</h2>

        <div className="space-y-5 text-lg text-gray-300">
          <div>
            <span className="font-bold text-white">📞 Phone:</span>
            <br />
            078 162 8385
            <br />
            078 411 4038
          </div>

          <div>
            <span className="font-bold text-white">📍 Location:</span>
            <br />
            11 Plew Crescent
            <br />
            Cotswold Hills
            <br />
            Malbereign
          </div>

          <div>
            <span className="font-bold text-white">✉ Email:</span>
            <br />
            charzlaundry@gmail.com
          </div>
        </div>
      </div>

      <div className="bg-[#0b1250] rounded-[2rem] p-8 border border-purple-400/20">
        <h3 className="text-3xl font-bold mb-6">Send a Message</h3>

        <div className="space-y-4">
          <input
            type="text"
            placeholder="Your Name"
            className="w-full bg-white/10 border border-white/10 rounded-xl px-4 py-4 outline-none focus:border-purple-400"
          />

          <input
            type="email"
            placeholder="Your Email"
            className="w-full bg-white/10 border border-white/10 rounded-xl px-4 py-4 outline-none focus:border-purple-400"
          />

          <textarea
            rows="5"
            placeholder="Your Message"
            className="w-full bg-white/10 border border-white/10 rounded-xl px-4 py-4 outline-none focus:border-purple-400"
          ></textarea>

          <button className="w-full bg-purple-500 hover:bg-purple-600 transition py-4 rounded-xl font-bold text-lg">
            Send Message
          </button>
        </div>
      </div>
    </div>
  </section>

  {/* Footer */}
        {/* Floating WhatsApp Button */}
  <a
    href="https://wa.me/263781628385"
    target="_blank"
    rel="noopener noreferrer"
    className="fixed bottom-6 right-6 bg-green-500 hover:bg-green-600 transition p-5 rounded-full shadow-2xl z-50 text-3xl"
  >
    💬
  </a>

  {/* Customer Portal Section */}
  <section className="px-6 md:px-20 py-16">
    <div className="bg-gradient-to-br from-[#0b1250] to-[#131b68] rounded-[2rem] p-10 border border-purple-400/20 shadow-2xl">
      <div className="text-center mb-10">
        <h2 className="text-4xl md:text-5xl font-black mb-4 text-purple-400">
          CUSTOMER PORTAL
        </h2>
        <p className="text-gray-300 text-lg max-w-2xl mx-auto">
          VIP customers can securely login to monitor laundry progress, receive updates, and manage bookings online.
        </p>
      </div>

      <div className="grid md:grid-cols-2 gap-8">
        <div className="bg-white/5 rounded-[2rem] p-8 border border-white/10">
          <h3 className="text-3xl font-bold mb-6">Customer Login</h3>

          <div className="space-y-4">
            <input
              type="email"
              placeholder="Email Address"
              className="w-full bg-white/10 border border-white/10 rounded-xl px-4 py-4 outline-none focus:border-purple-400"
            />

            <input
              type="password"
              placeholder="Password"
              className="w-full bg-white/10 border border-white/10 rounded-xl px-4 py-4 outline-none focus:border-purple-400"
            />

            <button className="w-full bg-purple-500 hover:bg-purple-600 transition py-4 rounded-xl font-bold text-lg">
              Login
            </button>
          </div>
        </div>

        <div className="bg-white/5 rounded-[2rem] p-8 border border-white/10">
          <h3 className="text-3xl font-bold mb-6">Admin Dashboard Preview</h3>

          <div className="space-y-4 text-gray-300 text-lg">
            <div className="flex justify-between bg-white/5 p-4 rounded-xl">
              <span>Active Orders</span>
              <span className="font-bold text-purple-300">24</span>
            </div>

            <div className="flex justify-between bg-white/5 p-4 rounded-xl">
              <span>VIP Customers</span>
              <span className="font-bold text-purple-300">12</span>
            </div>

            <div className="flex justify-between bg-white/5 p-4 rounded-xl">
              <span>Express Orders</span>
              <span className="font-bold text-purple-300">8</span>
            </div>

            <div className="flex justify-between bg-white/5 p-4 rounded-xl">
              <span>Orders Ready</span>
              <span className="font-bold text-purple-300">15</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer className=""border-t border-white/10 py-8 text-center text-gray-400 text-sm px-6">
    © 2026 Charz Laundry Express • Laundry Made Easy. Life Made Better.
  </footer>
</div>

) }

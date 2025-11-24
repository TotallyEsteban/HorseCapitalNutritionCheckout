import React, { useState } from 'react';
import { ShoppingCart, CreditCard, Package, Users, TrendingUp, Settings, Bell, Search, ChevronRight, Download, Eye, Edit, Trash2, Check, X, AlertCircle } from 'lucide-react';

const HorseCapitalSystem = () => {
  const [activeView, setActiveView] = useState('checkout');
  const [checkoutStep, setCheckoutStep] = useState(1);

  // ==================== CHECKOUT FLOW ====================
  const CheckoutFlow = () => {
    const [cartItems, setCartItems] = useState([
      { id: 1, name: "Race Day Hydration Elite", price: 79.99, quantity: 2, image: "🏆" },
      { id: 2, name: "Performance Stack Complete", price: 149.99, quantity: 1, image: "💪" },
      { id: 3, name: "Genetic Testing - Performance", price: 799.00, quantity: 1, image: "🧬" }
    ]);

    const [customerInfo, setCustomerInfo] = useState({
      email: '',
      firstName: '',
      lastName: '',
      phone: ''
    });

    const [shippingInfo, setShippingInfo] = useState({
      address: '',
      city: '',
      state: '',
      zip: '',
      country: 'USA'
    });

    const [paymentInfo, setPaymentInfo] = useState({
      cardNumber: '',
      expiry: '',
      cvv: '',
      nameOnCard: ''
    });

    const subtotal = cartItems.reduce((sum, item) => sum + (item.price * item.quantity), 0);
    const shipping = subtotal > 150 ? 0 : 12.99;
    const tax = subtotal * 0.07;
    const total = subtotal + shipping + tax;

    const ProgressBar = () => (
      <div className="mb-8">
        <div className="flex items-center justify-between mb-2">
          {['Cart', 'Information', 'Shipping', 'Payment'].map((step, index) => (
            <div key={step} className="flex items-center flex-1">
              <div className={`flex items-center justify-center w-10 h-10 rounded-full border-2 ${
                index + 1 <= checkoutStep ? 'bg-blue-600 border-blue-600 text-white' : 'border-gray-300 text-gray-400'
              }`}>
                {index + 1 < checkoutStep ? <Check size={20} /> : index + 1}
              </div>
              <span className={`ml-2 text-sm font-medium ${index + 1 <= checkoutStep ? 'text-blue-600' : 'text-gray-400'}`}>
                {step}
              </span>
              {index < 3 && (
                <div className={`flex-1 h-0.5 mx-4 ${index + 1 < checkoutStep ? 'bg-blue-600' : 'bg-gray-300'}`} />
              )}
            </div>
          ))}
        </div>
      </div>
    );

    const CartStep = () => (
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div className="lg:col-span-2 space-y-4">
          <h2 className="text-2xl font-bold mb-4">Shopping Cart</h2>
          {cartItems.map(item => (
            <div key={item.id} className="flex items-center bg-white p-4 rounded-lg border">
              <div className="text-4xl mr-4">{item.image}</div>
              <div className="flex-1">
                <h3 className="font-semibold">{item.name}</h3>
                <p className="text-gray-600">${item.price.toFixed(2)}</p>
              </div>
              <div className="flex items-center space-x-4">
                <input 
                  type="number" 
                  value={item.quantity}
                  onChange={(e) => {
                    const newItems = cartItems.map(i => 
                      i.id === item.id ? {...i, quantity: parseInt(e.target.value) || 1} : i
                    );
                    setCartItems(newItems);
                  }}
                  className="w-16 px-2 py-1 border rounded text-center"
                  min="1"
                />
                <button className="text-red-500 hover:text-red-700">
                  <Trash2 size={20} />
                </button>
              </div>
            </div>
          ))}
          
          <div className="bg-blue-50 p-4 rounded-lg border border-blue-200">
            <div className="flex items-start space-x-2">
              <AlertCircle className="text-blue-600 mt-1" size={20} />
              <div>
                <p className="font-medium text-blue-900">🎉 Free Shipping Unlocked!</p>
                <p className="text-sm text-blue-700">Your order qualifies for free shipping (orders $150+)</p>
              </div>
            </div>
          </div>

          <div className="flex space-x-4">
            <input 
              type="text" 
              placeholder="Discount code"
              className="flex-1 px-4 py-2 border rounded-lg"
            />
            <button className="px-6 py-2 bg-gray-200 text-gray-700 rounded-lg hover:bg-gray-300">
              Apply
            </button>
          </div>
        </div>

        <div className="lg:col-span-1">
          <div className="bg-white p-6 rounded-lg border sticky top-4">
            <h3 className="text-xl font-bold mb-4">Order Summary</h3>
            <div className="space-y-2 mb-4">
              <div className="flex justify-between">
                <span>Subtotal</span>
                <span>${subtotal.toFixed(2)}</span>
              </div>
              <div className="flex justify-between">
                <span>Shipping</span>
                <span className={shipping === 0 ? 'text-green-600 font-medium' : ''}>
                  {shipping === 0 ? 'FREE' : `$${shipping.toFixed(2)}`}
                </span>
              </div>
              <div className="flex justify-between">
                <span>Tax</span>
                <span>${tax.toFixed(2)}</span>
              </div>
              <div className="border-t pt-2 flex justify-between font-bold text-lg">
                <span>Total</span>
                <span>${total.toFixed(2)}</span>
              </div>
            </div>
            <button 
              onClick={() => setCheckoutStep(2)}
              className="w-full bg-blue-600 text-white py-3 rounded-lg font-semibold hover:bg-blue-700"
            >
              Proceed to Checkout
            </button>
            <p className="text-xs text-gray-500 text-center mt-3">
              🔒 Secure checkout powered by Stripe
            </p>
          </div>
        </div>
      </div>
    );

    const InformationStep = () => (
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div className="lg:col-span-2">
          <h2 className="text-2xl font-bold mb-6">Contact Information</h2>
          <form className="space-y-4">
            <div>
              <label className="block text-sm font-medium mb-1">Email Address</label>
              <input 
                type="email"
                value={customerInfo.email}
                onChange={(e) => setCustomerInfo({...customerInfo, email: e.target.value})}
                className="w-full px-4 py-2 border rounded-lg"
                placeholder="you@example.com"
              />
              <p className="text-xs text-gray-500 mt-1">Order updates will be sent to this email</p>
            </div>

            <div className="grid grid-cols-2 gap-4">
              <div>
                <label className="block text-sm font-medium mb-1">First Name</label>
                <input 
                  type="text"
                  value={customerInfo.firstName}
                  onChange={(e) => setCustomerInfo({...customerInfo, firstName: e.target.value})}
                  className="w-full px-4 py-2 border rounded-lg"
                />
              </div>
              <div>
                <label className="block text-sm font-medium mb-1">Last Name</label>
                <input 
                  type="text"
                  value={customerInfo.lastName}
                  onChange={(e) => setCustomerInfo({...customerInfo, lastName: e.target.value})}
                  className="w-full px-4 py-2 border rounded-lg"
                />
              </div>
            </div>

            <div>
              <label className="block text-sm font-medium mb-1">Phone Number</label>
              <input 
                type="tel"
                value={customerInfo.phone}
                onChange={(e) => setCustomerInfo({...customerInfo, phone: e.target.value})}
                className="w-full px-4 py-2 border rounded-lg"
                placeholder="(555) 123-4567"
              />
            </div>

            <div className="flex items-start space-x-2 bg-yellow-50 p-4 rounded-lg border border-yellow-200">
              <AlertCircle className="text-yellow-600 mt-1 flex-shrink-0" size={20} />
              <div>
                <p className="text-sm font-medium text-yellow-900">Genetic Testing Kit Included</p>
                <p className="text-xs text-yellow-700 mt-1">
                  Your order includes genetic testing. The kit will ship separately with detailed instructions.
                </p>
              </div>
            </div>

            <div className="flex space-x-4 pt-4">
              <button 
                type="button"
                onClick={() => setCheckoutStep(1)}
                className="px-6 py-2 border rounded-lg hover:bg-gray-50"
              >
                Back to Cart
              </button>
              <button 
                type="button"
                onClick={() => setCheckoutStep(3)}
                className="flex-1 bg-blue-600 text-white py-2 rounded-lg font-semibold hover:bg-blue-700"
              >
                Continue to Shipping
              </button>
            </div>
          </form>
        </div>

        <div className="lg:col-span-1">
          <OrderSummaryPanel subtotal={subtotal} shipping={shipping} tax={tax} total={total} />
        </div>
      </div>
    );

    const ShippingStep = () => (
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div className="lg:col-span-2">
          <h2 className="text-2xl font-bold mb-6">Shipping Address</h2>
          <form className="space-y-4">
            <div>
              <label className="block text-sm font-medium mb-1">Street Address</label>
              <input 
                type="text"
                value={shippingInfo.address}
                onChange={(e) => setShippingInfo({...shippingInfo, address: e.target.value})}
                className="w-full px-4 py-2 border rounded-lg"
                placeholder="123 Main Street"
              />
            </div>

            <div className="grid grid-cols-2 gap-4">
              <div>
                <label className="block text-sm font-medium mb-1">City</label>
                <input 
                  type="text"
                  value={shippingInfo.city}
                  onChange={(e) => setShippingInfo({...shippingInfo, city: e.target.value})}
                  className="w-full px-4 py-2 border rounded-lg"
                />
              </div>
              <div>
                <label className="block text-sm font-medium mb-1">State</label>
                <select 
                  value={shippingInfo.state}
                  onChange={(e) => setShippingInfo({...shippingInfo, state: e.target.value})}
                  className="w-full px-4 py-2 border rounded-lg"
                >
                  <option value="">Select State</option>
                  <option value="FL">Florida</option>
                  <option value="CA">California</option>
                  <option value="NY">New York</option>
                  <option value="TX">Texas</option>
                </select>
              </div>
            </div>

            <div className="grid grid-cols-2 gap-4">
              <div>
                <label className="block text-sm font-medium mb-1">ZIP Code</label>
                <input 
                  type="text"
                  value={shippingInfo.zip}
                  onChange={(e) => setShippingInfo({...shippingInfo, zip: e.target.value})}
                  className="w-full px-4 py-2 border rounded-lg"
                />
              </div>
              <div>
                <label className="block text-sm font-medium mb-1">Country</label>
                <select 
                  value={shippingInfo.country}
                  onChange={(e) => setShippingInfo({...shippingInfo, country: e.target.value})}
                  className="w-full px-4 py-2 border rounded-lg"
                >
                  <option value="USA">United States</option>
                  <option value="CA">Canada</option>
                </select>
              </div>
            </div>

            <div className="bg-white border rounded-lg p-4">
              <h3 className="font-semibold mb-3">Shipping Method</h3>
              <div className="space-y-2">
                <label className="flex items-center justify-between p-3 border rounded-lg cursor-pointer hover:bg-gray-50">
                  <div className="flex items-center">
                    <input type="radio" name="shipping" defaultChecked className="mr-3" />
                    <div>
                      <div className="font-medium">Standard Shipping</div>
                      <div className="text-sm text-gray-600">5-7 business days</div>
                    </div>
                  </div>
                  <span className="font-semibold text-green-600">FREE</span>
                </label>
                <label className="flex items-center justify-between p-3 border rounded-lg cursor-pointer hover:bg-gray-50">
                  <div className="flex items-center">
                    <input type="radio" name="shipping" className="mr-3" />
                    <div>
                      <div className="font-medium">Express Shipping</div>
                      <div className="text-sm text-gray-600">2-3 business days</div>
                    </div>
                  </div>
                  <span className="font-semibold">$24.99</span>
                </label>
                <label className="flex items-center justify-between p-3 border rounded-lg cursor-pointer hover:bg-gray-50">
                  <div className="flex items-center">
                    <input type="radio" name="shipping" className="mr-3" />
                    <div>
                      <div className="font-medium">Overnight Shipping</div>
                      <div className="text-sm text-gray-600">Next business day</div>
                    </div>
                  </div>
                  <span className="font-semibold">$49.99</span>
                </label>
              </div>
            </div>

            <div className="flex space-x-4 pt-4">
              <button 
                type="button"
                onClick={() => setCheckoutStep(2)}
                className="px-6 py-2 border rounded-lg hover:bg-gray-50"
              >
                Back
              </button>
              <button 
                type="button"
                onClick={() => setCheckoutStep(4)}
                className="flex-1 bg-blue-600 text-white py-2 rounded-lg font-semibold hover:bg-blue-700"
              >
                Continue to Payment
              </button>
            </div>
          </form>
        </div>

        <div className="lg:col-span-1">
          <OrderSummaryPanel subtotal={subtotal} shipping={shipping} tax={tax} total={total} />
        </div>
      </div>
    );

    const PaymentStep = () => (
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div className="lg:col-span-2">
          <h2 className="text-2xl font-bold mb-6">Payment Information</h2>
          <form className="space-y-6">
            <div className="bg-white border rounded-lg p-4">
              <div className="flex items-center justify-between mb-4">
                <h3 className="font-semibold">Payment Method</h3>
                <div className="flex space-x-2">
                  <CreditCard size={24} className="text-gray-400" />
                  <span className="text-sm text-gray-600">Secure payment by Stripe</span>
                </div>
              </div>

              <div className="space-y-4">
                <div>
                  <label className="block text-sm font-medium mb-1">Card Number</label>
                  <input 
                    type="text"
                    value={paymentInfo.cardNumber}
                    onChange={(e) => setPaymentInfo({...paymentInfo, cardNumber: e.target.value})}
                    className="w-full px-4 py-2 border rounded-lg"
                    placeholder="1234 5678 9012 3456"
                  />
                </div>

                <div className="grid grid-cols-2 gap-4">
                  <div>
                    <label className="block text-sm font-medium mb-1">Expiry Date</label>
                    <input 
                      type="text"
                      value={paymentInfo.expiry}
                      onChange={(e) => setPaymentInfo({...paymentInfo, expiry: e.target.value})}
                      className="w-full px-4 py-2 border rounded-lg"
                      placeholder="MM/YY"
                    />
                  </div>
                  <div>
                    <label className="block text-sm font-medium mb-1">CVV</label>
                    <input 
                      type="text"
                      value={paymentInfo.cvv}
                      onChange={(e) => setPaymentInfo({...paymentInfo, cvv: e.target.value})}
                      className="w-full px-4 py-2 border rounded-lg"
                      placeholder="123"
                    />
                  </div>
                </div>

                <div>
                  <label className="block text-sm font-medium mb-1">Name on Card</label>
                  <input 
                    type="text"
                    value={paymentInfo.nameOnCard}
                    onChange={(e) => setPaymentInfo({...paymentInfo, nameOnCard: e.target.value})}
                    className="w-full px-4 py-2 border rounded-lg"
                  />
                </div>
              </div>
            </div>

            <div className="bg-blue-50 border border-blue-200 rounded-lg p-4">
              <h3 className="font-semibold mb-3">Or pay with</h3>
              <div className="grid grid-cols-3 gap-3">
                <button type="button" className="bg-white border-2 border-gray-300 rounded-lg py-3 font-semibold hover:border-blue-500">
                  PayPal
                </button>
                <button type="button" className="bg-black text-white rounded-lg py-3 font-semibold hover:bg-gray-800">
                  Apple Pay
                </button>
                <button type="button" className="bg-purple-600 text-white rounded-lg py-3 font-semibold hover:bg-purple-700">
                  Shop Pay
                </button>
              </div>
            </div>

            <div className="bg-gray-50 border rounded-lg p-4">
              <div className="flex items-start space-x-2">
                <input type="checkbox" className="mt-1" id="terms" />
                <label htmlFor="terms" className="text-sm text-gray-700">
                  I agree to the <a href="#" className="text-blue-600 underline">Terms of Service</a> and <a href="#" className="text-blue-600 underline">Privacy Policy</a>. I understand genetic testing requires a hair sample and results take 2-3 weeks.
                </label>
              </div>
            </div>

            <div className="flex space-x-4">
              <button 
                type="button"
                onClick={() => setCheckoutStep(3)}
                className="px-6 py-2 border rounded-lg hover:bg-gray-50"
              >
                Back
              </button>
              <button 
                type="submit"
                className="flex-1 bg-green-600 text-white py-3 rounded-lg font-semibold hover:bg-green-700 flex items-center justify-center"
              >
                <span>Complete Order • ${total.toFixed(2)}</span>
              </button>
            </div>
          </form>
        </div>

        <div className="lg:col-span-1">
          <OrderSummaryPanel subtotal={subtotal} shipping={shipping} tax={tax} total={total} />
          
          <div className="mt-4 bg-green-50 border border-green-200 rounded-lg p-4">
            <h4 className="font-semibold text-green-900 mb-2">💯 Satisfaction Guaranteed</h4>
            <p className="text-sm text-green-700">30-day money-back guarantee on all products</p>
          </div>
        </div>
      </div>
    );

    const OrderSummaryPanel = ({ subtotal, shipping, tax, total }) => (
      <div className="bg-white p-6 rounded-lg border sticky top-4">
        <h3 className="text-xl font-bold mb-4">Order Summary</h3>
        <div className="space-y-3 mb-4">
          {cartItems.map(item => (
            <div key={item.id} className="flex justify-between text-sm">
              <span className="flex items-center">
                <span className="mr-2">{item.image}</span>
                {item.name} × {item.quantity}
              </span>
              <span className="font-medium">${(item.price * item.quantity).toFixed(2)}</span>
            </div>
          ))}
        </div>
        <div className="border-t pt-3 space-y-2">
          <div className="flex justify-between">
            <span>Subtotal</span>
            <span>${subtotal.toFixed(2)}</span>
          </div>
          <div className="flex justify-between">
            <span>Shipping</span>
            <span className={shipping === 0 ? 'text-green-600 font-medium' : ''}>
              {shipping === 0 ? 'FREE' : `$${shipping.toFixed(2)}`}
            </span>
          </div>
          <div className="flex justify-between">
            <span>Tax</span>
            <span>${tax.toFixed(2)}</span>
          </div>
          <div className="border-t pt-2 flex justify-between font-bold text-lg">
            <span>Total</span>
            <span>${total.toFixed(2)}</span>
          </div>
        </div>
      </div>
    );

    return (
      <div className="min-h-screen bg-gray-50 py-8">
        <div className="max-w-7xl mx-auto px-4">
          <div className="mb-8">
            <h1 className="text-3xl font-bold">Checkout</h1>
          </div>
          <ProgressBar />
          {checkoutStep === 1 && <CartStep />}
          {checkoutStep === 2 && <InformationStep />}
          {checkoutStep === 3 && <ShippingStep />}
          {checkoutStep === 4 && <PaymentStep />}
        </div>
      </div>
    );
  };

  // ==================== ADMIN DASHBOARD ====================
  const AdminDashboard = () => {
    const [activeSection, setActiveSection] = useState('overview');

    const stats = [
      { label: 'Total Revenue', value: '$54,220', change: '+23%', icon: TrendingUp, color: 'green' },
      { label: 'Orders', value: '147', change: '+12%', icon: Package, color: 'blue' },
      { label: 'Customers', value: '89', change: '+18%', icon: Users, color: 'purple' },
      { label: 'Genetic Tests', value: '23', change: '+156%', icon: Users, color: 'pink' }
    ];

    const recentOrders = [
      { id: 'ORD-1234', customer: 'Sarah Chen', product: 'Genetic Testing - Performance', amount: 799.00, status: 'Processing', date: '2024-11-18' },
      { id: 'ORD-1233', customer: 'John Martinez', product: 'Race Day Hydration Elite', amount: 79.99, status: 'Shipped', date: '2024-11-17' },
      { id: 'ORD-1232', customer: 'Maria Rodriguez', product: 'Performance Stack Bundle', amount: 149.99, status: 'Delivered', date: '2024-11-16' },
      { id: 'ORD-1231', customer: 'David Thompson', product: 'Bulk Order - 12 Units', amount: 959.88, status: 'Pending', date: '2024-11-15' }
    ];

    const geneticTests = [
      { id: 'GT-001', horse: 'Thunder Strike', owner: 'Sarah Chen', status: 'Sample Received', progress: 40, date: '2024-11-15' },
      { id: 'GT-002', horse: 'Midnight Glory', owner: 'John Martinez', status: 'Analysis Complete', progress: 100, date: '2024-11-10' },
      { id: 'GT-003', horse: 'Storm Runner', owner: 'Maria Rodriguez', status: 'Kit Shipped', progress: 20, date: '2024-11-18' }
    ];

    return (
      <div className="min-h-screen bg-gray-50">
        {/* Admin Header */}
        <div className="bg-white border-b">
          <div className="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
            <h1 className="text-xl font-bold">Horse Capital Admin</h1>
            <div className="flex items-center space-x-4">
              <button className="relative p-2 hover:bg-gray-100 rounded-lg">
                <Bell size={20} />
                <span className="absolute top-1 right-1 w-2 h-2 bg-red-500 rounded-full"></span>
              </button>
              <div className="w-8 h-8 bg-blue-600 rounded-full flex items-center justify-center text-white font-semibold">
                S
              </div>
            </div>
          </div>
        </div>

        <div className="max-w-7xl mx-auto px-4 py-8">
          {/* Navigation Tabs */}
          <div className="flex space-x-4 mb-8">
            {[
              { id: 'overview', label: 'Overview' },
              { id: 'orders', label: 'Orders' },
              { id: 'genetic', label: 'Genetic Tests' },
              { id: 'customers', label: 'Customers' },
              { id: 'products', label: 'Products' },
              { id: 'settings', label: 'Settings' }
            ].map(tab => (
              <button
                key={tab.id}
                onClick={() => setActiveSection(tab.id)}
                className={`px-4 py-2 rounded-lg font-medium ${
                  activeSection === tab.id
                    ? 'bg-blue-600 text-white'
                    : 'bg-white text-gray-700 hover:bg-gray-50'
                }`}
              >
                {tab.label}
              </button>
            ))}
          </div>

          {/* Overview Section */}
          {activeSection === 'overview' && (
            <>
              {/* Stats Grid */}
              <div className="grid grid-cols-1 md:grid-cols-4 gap-6 mb-8">
                {stats.map((stat, index) => {
                  const Icon = stat.icon;
                  return (
                    <div key={index} className="bg-white p-6 rounded-lg border">
                      <div className="flex items-center justify-between mb-2">
                        <span className="text-gray-600 text-sm">{stat.label}</span>
                        <Icon size={20} className={`text-${stat.color}-600`} />
                      </div>
                      <div className="text-3xl font-bold mb-1">{stat.value}</div>
                      <div className={`text-sm text-${stat.color}-600`}>{stat.change} from last month</div>
                    </div>
                  );
                })}
              </div>

              {/* Recent Orders */}
              <div className="bg-white rounded-lg border mb-8">
                <div className="p-6 border-b flex items-center justify-between">
                  <h2 className="text-xl font-bold">Recent Orders</h2>
                  <button className="text-blue-600 text-sm font-medium">View All</button>
                </div>
                <div className="overflow-x-auto">
                  <table className="w-full">
                    <thead className="bg-gray-50">
                      <tr>
                        <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Order ID</th>
                        <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Customer</th>
                        <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Product</th>
                        <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Amount</th>
                        <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Status</th>
                        <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Actions</th>
                      </tr>
                    </thead>
                    <tbody className="divide-y">
                      {recentOrders.map(order => (
                        <tr key={order.id} className="hover:bg-gray-50">
                          <td className="px-6 py-4 text-sm font-medium">{order.id}</td>
                          <td className="px-6 py-4 text-sm">{order.customer}</td>
                          <td className="px-6 py-4 text-sm">{order.product}</td>
                          <td className="px-6 py-4 text-sm font-medium">${order.amount.toFixed(2)}</td>
                          <td className="px-6 py-4">
                            <span className={`px-2 py-1 text-xs font-medium rounded-full ${
                              order.status === 'Delivered' ? 'bg-green-100 text-green-800' :
                              order.status === 'Shipped' ? 'bg-blue-100 text-blue-800' :
                              order.status === 'Processing' ? 'bg-yellow-100 text-yellow-800' :
                              'bg-gray-100 text-gray-800'
                            }`}>
                              {order.status}
                            </span>
                          </td>
                          <td className="px-6 py-4 text-sm">
                            <button className="text-blue-600 hover:text-blue-800 mr-3">
                              <Eye size={16} />
                            </button>
                            <button className="text-gray-600 hover:text-gray-800">
                              <Edit size={16} />
                            </button>
                          </td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>

              {/* Genetic Testing Status */}
              <div className="bg-white rounded-lg border">
                <div className="p-6 border-b flex items-center justify-between">
                  <h2 className="text-xl font-bold">Genetic Testing Pipeline</h2>
                  <button className="text-blue-600 text-sm font-medium">View All Tests</button>
                </div>
                <div className="p-6 space-y-4">
                  {geneticTests.map(test => (
                    <div key={test.id} className="border rounded-lg p-4">
                      <div className="flex items-center justify-between mb-3">
                        <div>
                          <div className="font-semibold">{test.horse}</div>
                          <div className="text-sm text-gray-600">Owner: {test.owner} • {test.id}</div>
                        </div>
                        <span className={`px-3 py-1 text-xs font-medium rounded-full ${
                          test.status === 'Analysis Complete' ? 'bg-green-100 text-green-800' :
                          test.status === 'Sample Received' ? 'bg-blue-100 text-blue-800' :
                          'bg-gray-100 text-gray-800'
                        }`}>
                          {test.status}
                        </span>
                      </div>
                      <div className="w-full bg-gray-200 rounded-full h-2">
                        <div 
                          className="bg-blue-600 h-2 rounded-full transition-all"
                          style={{ width: `${test.progress}%` }}
                        />
                      </div>
                      <div className="flex items-center justify-between mt-2">
                        <span className="text-xs text-gray-600">{test.date}</span>
                        <span className="text-xs font-medium">{test.progress}% Complete</span>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            </>
          )}

          {activeSection === 'genetic' && (
            <div className="bg-white rounded-lg border">
              <div className="p-6 border-b">
                <h2 className="text-xl font-bold mb-4">Genetic Testing Management</h2>
                <div className="flex space-x-4">
                  <input 
                    type="text" 
                    placeholder="Search tests..."
                    className="flex-1 px-4 py-2 border rounded-lg"
                  />
                  <select className="px-4 py-2 border rounded-lg">
                    <option>All Statuses</option>
                    <option>Kit Shipped</option>
                    <option>Sample Received</option>
                    <option>In Analysis</option>
                    <option>Complete</option>
                  </select>
                </div>
              </div>
              <div className="p-6">
                <p className="text-gray-600">Detailed genetic testing management interface would go here...</p>
              </div>
            </div>
          )}
        </div>
      </div>
    );
  };

  // ==================== MAIN VIEW SELECTOR ====================
  return (
    <div>
      {/* View Selector for Demo */}
      <div className="bg-gray-900 text-white p-4">
        <div className="max-w-7xl mx-auto flex items-center justify-between">
          <h1 className="text-xl font-bold">Horse Capital Nutrition - System Demo</h1>
          <div className="flex space-x-4">
            <button
              onClick={() => setActiveView('checkout')}
              className={`px-4 py-2 rounded ${activeView === 'checkout' ? 'bg-blue-600' : 'bg-gray-700'}`}
            >
              Customer Checkout
            </button>
            <button
              onClick={() => setActiveView('admin')}
              className={`px-4 py-2 rounded ${activeView === 'admin' ? 'bg-blue-600' : 'bg-gray-700'}`}
            >
              Admin Dashboard
            </button>
          </div>
        </div>
      </div>

      {/* Render Active View */}
      {activeView === 'checkout' ? <CheckoutFlow /> : <AdminDashboard />}
    </div>
  );
};

export default HorseCapitalSystem;

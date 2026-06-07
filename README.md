<!-- Add this inside the <body> of the Council website, after the existing sections -->
<section id="preorder" style="padding: 4rem 0; background: #fef5e7;">
    <div class="container">
        <h2 class="section-title">Pre‑order the Council T‑shirt</h2>
        <div style="display: flex; flex-wrap: wrap; gap: 2rem; align-items: flex-start;">
            <div style="flex: 1; min-width: 200px; text-align: center;">
                <div style="background: #0A2F6C; border-radius: 24px; padding: 1rem; color: white;">
                    <p style="font-size: 1.2rem; font-weight: bold;">ANuAK COUNCIL</p>
                    <p>Elders · Chiefs · Kings</p>
                    <hr style="margin: 1rem 0;">
                    <p>👕 Unisex heavy cotton</p>
                    <p>🎨 Deep blue, Dark green, Black</p>
                    <p>💰 $30 USD (plus shipping)</p>
                </div>
            </div>
            <div style="flex: 2;">
                <form action="https://formspree.io/f/your-endpoint" method="POST">
                    <div style="margin-bottom: 1rem;">
                        <label>Full name *</label><br>
                        <input type="text" name="name" required style="width:100%; padding:0.5rem;">
                    </div>
                    <div style="margin-bottom: 1rem;">
                        <label>Email (encrypted preferred) *</label><br>
                        <input type="email" name="email" required style="width:100%; padding:0.5rem;">
                    </div>
                    <div style="margin-bottom: 1rem;">
                        <label>Shipping address *</label><br>
                        <textarea name="address" rows="3" required style="width:100%; padding:0.5rem;"></textarea>
                    </div>
                    <div style="display: flex; gap: 1rem; flex-wrap: wrap;">
                        <select name="color" style="flex:1; padding:0.5rem;">
                            <option>Deep Blue</option>
                            <option>Dark Green</option>
                            <option>Black</option>
                        </select>
                        <select name="size" style="flex:1; padding:0.5rem;">
                            <option>XS</option><option>S</option><option>M</option><option>L</option>
                            <option>XL</option><option>2XL</option><option>3XL</option><option>4XL</option>
                        </select>
                        <input type="number" name="quantity" min="1" value="1" style="flex:1; padding:0.5rem;">
                    </div>
                    <div style="margin-top: 1rem;">
                        <input type="hidden" name="_subject" value="Council T‑shirt pre‑order">
                        <input type="hidden" name="_replyto" value="">
                        <button type="submit" style="background: #FFC107; border: none; padding: 0.75rem 2rem; border-radius: 40px; font-weight: bold; cursor: pointer;">Pre‑order now</button>
                    </div>
                </form>
                <p style="font-size: 0.8rem; margin-top: 1rem;">✈️ Shipping $5 US/Canada, $15 international. Proceeds support the Council’s cultural preservation work.</p>
            </div>
        </div>
    </div>
</section>

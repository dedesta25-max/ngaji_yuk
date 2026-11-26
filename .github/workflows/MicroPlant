
-- =====================================================
-- MICROPLANT DATABASE
-- Smart Plant Health & Microorganism Detection
-- =====================================================

-- 1. PROFILES
CREATE TABLE IF NOT EXISTS public.profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    full_name TEXT,
    username TEXT UNIQUE,
    avatar_url TEXT,
    bio TEXT,
    role TEXT DEFAULT 'user'
        CHECK (role IN ('user', 'admin')),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 2. PLANT SPECIES
CREATE TABLE IF NOT EXISTS public.plant_species (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    scientific_name TEXT,
    category TEXT,
    description TEXT,
    temperature_min NUMERIC,
    temperature_max NUMERIC,
    humidity_min NUMERIC,
    humidity_max NUMERIC,
    soil_moisture_min NUMERIC,
    soil_moisture_max NUMERIC,
    light_requirements TEXT,
    watering_info TEXT,
    image_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 3. MY PLANTS
CREATE TABLE IF NOT EXISTS public.my_plants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    species_id UUID REFERENCES public.plant_species(id) ON DELETE SET NULL,
    plant_name TEXT NOT NULL,
    nickname TEXT,
    image_url TEXT,
    planted_at DATE,
    location TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 4. DISEASE INFORMATION
CREATE TABLE IF NOT EXISTS public.disease_info (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    scientific_name TEXT,
    symptoms TEXT,
    causes TEXT,
    affected_plants TEXT,
    treatment TEXT,
    prevention TEXT,
    reference_url TEXT,
    image_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 5. MICROORGANISM INFORMATION
CREATE TABLE IF NOT EXISTS public.microorganism_info (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    scientific_name TEXT,
    microorganism_type TEXT,
    description TEXT,
    associated_diseases TEXT,
    affected_plants TEXT,
    management TEXT,
    prevention TEXT,
    reference_url TEXT,
    image_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 6. PEST INFORMATION
CREATE TABLE IF NOT EXISTS public.pest_info (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    scientific_name TEXT,
    description TEXT,
    symptoms TEXT,
    affected_plants TEXT,
    management TEXT,
    prevention TEXT,
    reference_url TEXT,
    image_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 7. DETECTION HISTORY
CREATE TABLE IF NOT EXISTS public.detection_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    plant_id UUID REFERENCES public.my_plants(id) ON DELETE SET NULL,
    image_url TEXT,
    plant_name TEXT,
    detection_type TEXT,
    predicted_name TEXT,
    scientific_name TEXT,
    confidence NUMERIC CHECK (
        confidence IS NULL OR (confidence >= 0 AND confidence <= 1)
    ),
    symptoms TEXT,
    risk_level TEXT,
    recommendations TEXT,
    prevention TEXT,
    model_name TEXT,
    verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 8. ENVIRONMENT RECORDS
CREATE TABLE IF NOT EXISTS public.environment_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    plant_id UUID REFERENCES public.my_plants(id) ON DELETE SET NULL,
    temperature NUMERIC,
    air_humidity NUMERIC,
    soil_moisture NUMERIC,
    light_intensity NUMERIC,
    soil_ph NUMERIC,
    source TEXT DEFAULT 'manual',
    recorded_at TIMESTAMPTZ DEFAULT NOW()
);

-- 9. CARE GUIDES
CREATE TABLE IF NOT EXISTS public.care_guides (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    species_id UUID REFERENCES public.plant_species(id) ON DELETE SET NULL,
    title TEXT NOT NULL,
    category TEXT,
    description TEXT,
    instructions TEXT,
    source_url TEXT,
    image_url TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 10. CARE SCHEDULE
CREATE TABLE IF NOT EXISTS public.care_schedule (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    plant_id UUID REFERENCES public.my_plants(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    care_type TEXT,
    description TEXT,
    scheduled_at TIMESTAMPTZ NOT NULL,
    completed BOOLEAN DEFAULT FALSE,
    completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 11. PLANT NOTES
CREATE TABLE IF NOT EXISTS public.plant_notes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    plant_id UUID REFERENCES public.my_plants(id) ON DELETE CASCADE,
    title TEXT,
    content TEXT,
    image_url TEXT,
    recorded_at TIMESTAMPTZ DEFAULT NOW()
);

-- 12. ARTICLES
CREATE TABLE IF NOT EXISTS public.articles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    author_id UUID REFERENCES auth.users(id) ON DELETE SET NULL,
    title TEXT NOT NULL,
    slug TEXT UNIQUE,
    category TEXT,
    content TEXT,
    excerpt TEXT,
    image_url TEXT,
    published BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 13. COMMUNITY POSTS
CREATE TABLE IF NOT EXISTS public.community_posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    title TEXT,
    content TEXT NOT NULL,
    image_url TEXT,
    post_type TEXT DEFAULT 'discussion',
    published BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 14. COMMUNITY COMMENTS
CREATE TABLE IF NOT EXISTS public.community_comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    post_id UUID NOT NULL REFERENCES public.community_posts(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- =====================================================
-- INDEXES
-- =====================================================

CREATE INDEX IF NOT EXISTS idx_my_plants_user
ON public.my_plants(user_id);

CREATE INDEX IF NOT EXISTS idx_detection_user
ON public.detection_history(user_id);

CREATE INDEX IF NOT EXISTS idx_environment_user
ON public.environment_records(user_id);

CREATE INDEX IF NOT EXISTS idx_care_schedule_user
ON public.care_schedule(user_id);

CREATE INDEX IF NOT EXISTS idx_notes_user
ON public.plant_notes(user_id);

CREATE INDEX IF NOT EXISTS idx_posts_user
ON public.community_posts(user_id);

CREATE INDEX IF NOT EXISTS idx_comments_post
ON public.community_comments(post_id);

CREATE INDEX IF NOT EXISTS idx_detection_created
ON public.detection_history(created_at DESC);

CREATE INDEX IF NOT EXISTS idx_environment_recorded
ON public.environment_records(recorded_at DESC);

-- =====================================================
-- AUTOMATIC PROFILE CREATION
-- =====================================================

CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = ''
AS $$
BEGIN
    INSERT INTO public.profiles (id, full_name)
    VALUES (
        NEW.id,
        NEW.raw_user_meta_data ->> 'full_name'
    );

    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS on_auth_user_created
ON auth.users;

CREATE TRIGGER on_auth_user_created
AFTER INSERT ON auth.users
FOR EACH ROW
EXECUTE FUNCTION public.handle_new_user();

-- =====================================================
-- ENABLE ROW LEVEL SECURITY (RLS)
-- =====================================================

ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.plant_species ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.my_plants ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.disease_info ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.microorganism_info ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.pest_info ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.detection_history ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.environment_records ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.care_guides ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.care_schedule ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.plant_notes ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.articles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.community_posts ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.community_comments ENABLE ROW LEVEL SECURITY;

-- =====================================================
-- PROFILE POLICIES
-- =====================================================

CREATE POLICY "Profiles are viewable by authenticated users"
ON public.profiles
FOR SELECT TO authenticated
USING (true);

CREATE POLICY "Users update own profile"
ON public.profiles
FOR UPDATE TO authenticated
USING (auth.uid() = id)
WITH CHECK (auth.uid() = id);

-- =====================================================
-- PUBLIC REFERENCE DATA POLICIES
-- =====================================================

CREATE POLICY "Plant species are publicly readable"
ON public.plant_species
FOR SELECT TO anon, authenticated
USING (true);

CREATE POLICY "Disease info is publicly readable"
ON public.disease_info
FOR SELECT TO anon, authenticated
USING (true);

CREATE POLICY "Microorganism info is publicly readable"
ON public.microorganism_info
FOR SELECT TO anon, authenticated
USING (true);

CREATE POLICY "Pest info is publicly readable"
ON public.pest_info
FOR SELECT TO anon, authenticated
USING (true);

CREATE POLICY "Care guides are publicly readable"
ON public.care_guides
FOR SELECT TO anon, authenticated
USING (true);

CREATE POLICY "Published articles are publicly readable"
ON public.articles
FOR SELECT TO anon, authenticated
USING (published = true);

-- =====================================================
-- MY PLANTS POLICIES
-- =====================================================

CREATE POLICY "Users view own plants"
ON public.my_plants
FOR SELECT TO authenticated
USING (auth.uid() = user_id);

CREATE POLICY "Users insert own plants"
ON public.my_plants
FOR INSERT TO authenticated
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own plants"
ON public.my_plants
FOR UPDATE TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users delete own plants"
ON public.my_plants
FOR DELETE TO authenticated
USING (auth.uid() = user_id);

-- =====================================================
-- DETECTION HISTORY POLICIES
-- =====================================================

CREATE POLICY "Users view own detection"
ON public.detection_history
FOR SELECT TO authenticated
USING (auth.uid() = user_id);

CREATE POLICY "Users insert own detection"
ON public.detection_history
FOR INSERT TO authenticated
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own detection"
ON public.detection_history
FOR UPDATE TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users delete own detection"
ON public.detection_history
FOR DELETE TO authenticated
USING (auth.uid() = user_id);

-- =====================================================
-- ENVIRONMENT RECORDS POLICIES
-- =====================================================

CREATE POLICY "Users view own environment"
ON public.environment_records
FOR SELECT TO authenticated
USING (auth.uid() = user_id);

CREATE POLICY "Users insert own environment"
ON public.environment_records
FOR INSERT TO authenticated
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own environment"
ON public.environment_records
FOR UPDATE TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users delete own environment"
ON public.environment_records
FOR DELETE TO authenticated
USING (auth.uid() = user_id);

-- =====================================================
-- CARE SCHEDULE POLICIES
-- =====================================================

CREATE POLICY "Users view own schedule"
ON public.care_schedule
FOR SELECT TO authenticated
USING (auth.uid() = user_id);

CREATE POLICY "Users insert own schedule"
ON public.care_schedule
FOR INSERT TO authenticated
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own schedule"
ON public.care_schedule
FOR UPDATE TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users delete own schedule"
ON public.care_schedule
FOR DELETE TO authenticated
USING (auth.uid() = user_id);

-- =====================================================
-- PLANT NOTES POLICIES
-- =====================================================

CREATE POLICY "Users view own notes"
ON public.plant_notes
FOR SELECT TO authenticated
USING (auth.uid() = user_id);

CREATE POLICY "Users insert own notes"
ON public.plant_notes
FOR INSERT TO authenticated
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own notes"
ON public.plant_notes
FOR UPDATE TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users delete own notes"
ON public.plant_notes
FOR DELETE TO authenticated
USING (auth.uid() = user_id);

-- =====================================================
-- COMMUNITY POSTS POLICIES
-- =====================================================

CREATE POLICY "Public can view published posts"
ON public.community_posts
FOR SELECT TO anon, authenticated
USING (published = true);

CREATE POLICY "Users insert own posts"
ON public.community_posts
FOR INSERT TO authenticated
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own posts"
ON public.community_posts
FOR UPDATE TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users delete own posts"
ON public.community_posts
FOR DELETE TO authenticated
USING (auth.uid() = user_id);

-- =====================================================
-- COMMUNITY COMMENTS POLICIES
-- =====================================================

CREATE POLICY "Public can view comments"
ON public.community_comments
FOR SELECT TO anon, authenticated
USING (true);

CREATE POLICY "Users insert own comments"
ON public.community_comments
FOR INSERT TO authenticated
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own comments"
ON public.community_comments
FOR UPDATE TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users delete own comments"
ON public.community_comments
FOR DELETE TO authenticated
USING (auth.uid() = user_id);

-- =====================================================
-- END MICROPLANT DATABASE
-- =====================================================
